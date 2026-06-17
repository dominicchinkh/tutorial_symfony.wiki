# Symfony Workflow Integration (Pull Request State Machine)

This document outlines the architectural components, configuration updates, and customization strategies applied to a State Machine implementation in Symfony.

## Architectural Overview

The `pull_request` state machine automates and guards transitions for `PullRequest` entity instances. The implementation decouples lifecycle handling from the controller by using custom structural definition validators, custom metadata structures, lifecycle interceptors (guards, listeners, subscribers), and native Twig engine extensions.

```text
+------------------------------------------------------------------+
|                    Workflow Definition                           |
|  - Custom metadata ("title", "no_title_message")                 |
|  - Definition Validator: PullRequestValidator                    |
+------------------------------------------------------------------+
                               |
                               v
+------------------------------------------------------------------+
|                   Transition Guards & Interceptors               |
|  - Expression Language Guards: is_granted(), subject.methods()   |
|  - WorkflowGuardSubscriber (Blocks transitions programmatically) |
|  - PullRequestWorkflowListener (AsTransitionListener attribute)  |
+------------------------------------------------------------------+
                               |
                               v
+------------------------------------------------------------------+
|                    Controller & View Injection                   |
|  - Specific binding via #[Target('pull_request')]                |
|  - Bulk locator via #[AutowireLocator('workflow', 'name')]       |
|  - Twig Helpers: workflow_can(), workflow_metadata()             |
+------------------------------------------------------------------+
```

## Dependency Injection and Configuration

### Target and Locator Implementations

To circumvent service isolation within localized controllers, dependencies are bound explicitly via attributes rather than container-level lookup mechanisms.

* Specific Workflows: Bound explicitly to parameters matching structural names via the #[Target] attribute.

* Bulk Service Access: Multi-workflow collections are dynamically resolved and indexed by state name configurations using tag locators.

```PHP
public function workflow(
    #[Target('pull_request')] WorkflowInterface $pullRequestStateMachine,
    #[AutowireLocator('workflow', 'name')] ServiceLocator $workflows,
    #[AutowireLocator('workflow.state_machine', 'name')] ServiceLocator $stateMachine
): Response {
    // Fetches the specific configuration mapped to the given string key
    $tableWorkflow = $workflows->get('make_table');
}
```

### State Machine Lifecycle Events Configuration

The workflow bundle is explicitly configured to constrain event dispatching overhead to designated scopes via the events_to_dispatch instruction.

```PHP
'pull_request' => [
    'definition_validators' => [
        PullRequestValidator::class,
    ],
    'metadata' => [
        'title' => 'Pull Request Workflow',
    ],
    'type' => 'state_machine',
    'events_to_dispatch' => ['workflow.leave', 'workflow.completed'],
]
```

## Custom Definition Validation

To enforce rigid structure across development setups, the workflow lifecycle exposes custom compilation checks. The `PullRequestValidator` guarantees that runtime metadata attributes are not missing.

```PHP
namespace App\Validator\Workflow;

use Symfony\Component\Workflow\Definition;
use Symfony\Component\Workflow\Exception\InvalidDefinitionException;
use Symfony\Component\Workflow\Validator\DefinitionValidatorInterface;

final class PullRequestValidator implements DefinitionValidatorInterface
{
    public function validate(Definition $definition, string $name): void
    {
        if (!$definition->getMetadataStore()->getMetadata('title')) {
            throw new InvalidDefinitionException(sprintf('The workflow metadata title is missing in Workflow "%s".', $name));
        }
    }
}
```

## Guarding & intercepting Transitions

Transition rules are guarded using both fast inline Expression Language statements and multi-stage event subscribers.

### Expression Language Interceptors

Inline checks directly protect specific states from unauthenticated or non-permitted modifications.

* Role-Based Guards: The request_change transition requires specific authorization scopes.

* Subject Method Evaluation: The reject transition assesses domain state flags encapsulated within the entity instance dynamically.

```PHP
'request_change' => [
    'guard' => "is_granted('ROLE_REVIEWER')",
    'from'  => PullRequestState::Review,
    'to'    => PullRequestState::Coding,
],
'reject' => [
    'guard' => "subject.isRejectable()",
    'from'  => PullRequestState::Review,
    'to'    => PullRequestState::Closed,
]
```

### Event-Driven Blockers (`WorkflowGuardSubscriber`)

The `WorkflowGuardSubscriber` monitors transitions before execution. It reads contextual validation properties stored inside the workflow schema configuration maps (no_title_message) to alert or systematically reject changes.

```PHP
public function guardSubmit(GuardEvent $event): void
{
    /** @var PullRequest $pullRequest */
    $pullRequest = $event->getSubject();

    if (empty($pullRequest->getTitle())) {
        $event->setBlocked(true, 'This pull request cannot be marked as tested because it has no title.');

        $this->logger->alert(sprintf(
            'Guard Subscriber: Pull request (id: "%s") performed transition "%s" ... %s Blocking.',
            $event->getSubject()->getId(),
            $event->getTransition()->getName(),
            $event->getMetadata('no_title_message', $event->getTransition())
        ));
    }
}
```

### Selective Event Supression

Transitions can intentionally suppress specific lifecycle hooks (such as global notification broadsheets) by toggling context matrices dynamically inside the application runtime layer.

```PHP
$pullRequestStateMachine->apply(
    $pullRequest, 
    'wait_for_review', 
    [Workflow::DISABLE_ANNOUNCE_EVENT => true]
);
```

## UI Layer Integration (Twig Extensions)

Template functions provide reactive logic inside user views without exposing internal data structures or breaking model layers.

| Twig Helper Element                                | Purpose / Behavioral Output                                                     |
| -------------------------------------------------- | ------------------------------------------------------------------------------- |
| workflow_can(object, 'transition')                 | Boolean expression checking authorization rules and entity eligibility.         |
| workflow_transitions(object)                       | Iterates across all structurally unlocked pathways for the active place marker. |
| workflow_has_marked_place(object, 'place')         | Verifies whether the provided subject resides in the given lifecycle bucket.    |
| workflow_marked_places(object)                     | Lists all current discrete states applied to the structural entity.             |
| workflow_transition_blockers(object, 'transition') | Exposes collection objects indicating why an operation cannot be executed.      |
| workflow_metadata(object, 'key')                   | Retrieves custom metadata attributes defined on the structural state graph.     |

### Twig Execution Implementation Example

```Twig
<h3>Actions Available</h3>
{% for transition in workflow_transitions(pull_request) %}
    <p>{{ transition.name }}</p>
{% else %}
    <p>No actions available.</p>
{% endfor %}

<h3>Transition Blockers for Request Change</h3>
{% for blocker in workflow_transition_blockers(pull_request, 'request_change') %}
    <span class="error">{{ blocker.message }}</span>
{% endfor %}
```

