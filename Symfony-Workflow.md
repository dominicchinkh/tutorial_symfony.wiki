This document tracks how our State Machine automates, validates, and guards a Pull Request’s lifecycle from creation to merge.

## Executive Summary: The Execution Pipeline

Every state modification flows through four synchronized layers. If any step fails or is blocked, the entity state is preserved, and transactions roll back safely.

```Plaintext
[ 1. CONFIGURATION ]  --->  [ 2. VALIDATION ]  --->  [ 3. INTERCEPTION ]  --->  [ 4. REPRESENTATION ]
  - State Graph Enums         - Metadata Presence       - Expression Guards        - Twig Helpers
  - Target Association        - Structural Integrity    - Event Subscribers        - Blocker Queries
```

## Phase 1: Context Isolation & Configuration

We explicit map data models to our state graph definitions within the container. This decouples individual controller actions from global system modifications.

### Target Mapping & Explicit Association

We use the `supports` option to bind structural models tightly to our state machines. This mapping is what unlocks automated Twig functions down the line.

```PHP
// symfony/config/packages/workflow.php

'pull_request' => [
    'type' => 'state_machine',
    'supports' => [PullRequest::class], // Bridges the data entity to the graph
    'events_to_dispatch' => ['workflow.leave', 'workflow.completed'], // Limits event overhead
    'metadata' => [
        'title' => 'Pull Request Workflow',
    ],
]
```

### Decoupled Service Injection

To bypass controller runtime overhead, utilize explicit `#[Target]` bindings and collection locators to safely inject required graph matrices.

```PHP
// symfony/src/Controller/WorkflowController.php

public function workflow(
    #[Target('pull_request')] WorkflowInterface $pullRequestStateMachine,
    #[AutowireLocator('workflow', 'name')] ServiceLocator $workflows
): Response {
    // isolated target configuration matching parameter attributes directly
}
```

## Phase 2: Structural Verification (Definition Validation)

Before any entity interacts with the runtime engine, the configuration tree is validated during compilation. The `PullRequestValidator` checks that necessary metadata hooks exist to protect backend event alerts from crashing due to missing strings.

```PHP
// symfony/src/Validator/Workflow/PullRequestValidator.php

final class PullRequestValidator implements DefinitionValidatorInterface
{
    public function validate(Definition $definition, string $name): void
    {
        // Enforces structural integrity during cache warmups
        if (!$definition->getMetadataStore()->getMetadata('title')) {
            throw new InvalidDefinitionException(sprintf('The workflow metadata title is missing in Workflow "%s".', $name));
        }
    }
}
```

## Phase 3: Runtime Interception & Guard Rails

Transitions are strictly protected by a multi-tier gatekeeping process combining low-overhead Expression Language rules and runtime Event Subscribers.

```Plaintext
[ Apply Transition ] 
         |
         v
+------------------+
| Expression Guard | ---- (Fails) ----> [ Abort: HTTP 403 / Access Denied ]
+------------------+
         |
      (Passes)
         v
+------------------+
| Event Subscriber | ---- (No Title) -> [ Abort: Transition Blocked with Message ]
+------------------+
         |
      (Passes)
         v
 [ State Updated ]
```

### 1. Fast Expression Language Guards

High-level accessibility parameters verify permissions and context flags instantly without loading heavier event lifecycles.

```PHP
// symfony/config/packages/workflow.php

'request_change' => [
    'guard' => "is_granted('ROLE_REVIEWER')", // Security checks
    'from'  => PullRequestState::Review,
    'to'    => PullRequestState::Coding,
],
'reject' => [
    'guard' => "subject.isRejectable()",      // Business logic checks
    'from'  => PullRequestState::Review,
    'to'    => PullRequestState::Closed,
]
```

### 2. Programmatic Blockers (`WorkflowGuardSubscriber`)

When deep parameter validation is required, subscribers intercept execution right before the state updates. They can extract message variables directly out of configuration metadata fields to output contextual error details.

```PHP
// symfony/src/EventSubscriber/WorkflowLoggerSubscriber.php
// symfony/src/EventSubscriber/WorkflowGuardSubscriber.php

public function guardSubmit(GuardEvent $event): void
{
    $pullRequest = $event->getSubject();

    if (empty($pullRequest->getTitle())) {
        // Enforce the business rule dynamically
        $event->setBlocked(true, 'This pull request cannot be marked as tested because it has no title.');
        
        // Extract context error notifications from configuration metadata stores
        $message = $event->getMetadata('no_title_message', $event->getTransition());
        $this->logger->alert($message);
    }
}
```

## Phase 4: UI Representation & Twig Layer

Front-end components safely render structural pathways using native Twig helper functions. This ensures template logic never alters states or modifies operational data records.

```Twig
<!-- symfony/templates/workflow/workflow.html.twig -->

{# 1. Defensive action confirmation checking expressions and entity values #}
{% if workflow_can(pull_request, 'request_change') %}
    <button>Request Changes</button>
{% endif %}

{# 2. Action iteration looping across all valid destination transitions #}
{% for transition in workflow_transitions(pull_request) %}
    <span class="badge">{{ transition.name }}</span>
{% endfor %}

{# 3. Presenting user alerts extracted directly from the blocker stack #}
{% for blocker in workflow_transition_blockers(pull_request, 'request_change') %}
    <div class="alert alert-danger">{{ blocker.message }}</div>
{% endfor %}
```
