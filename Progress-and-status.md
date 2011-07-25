Here you will find an overview of the jPDL 3.2 supported elements and our progress with migration to BPMN2. 

* **Bold Faced** items are completed
* _Italics_ indicate in-progress, if possible with percentage to completion listed behind
* Normal texts is TODO.

## Process-definition (28%)
* **name**
* **description**
* swimlane
* _start-state_ (67%)
* _node_ (42%)
* _task-node_ (45%)
* super-state
* _process-state_ (50%)
* _fork_ (38%)
* _join_ (43%)
* _decision_ (50%)
* _end-state_ (40%)
* mail-node
* action
* script
* create-timer
* cancel-timer
* mail
* event
* exception-handler
* _task_ (23%)

## Start-state (67%)
* **name**
* **description**
* task
* **transition**
* **event**
* exception-handler

## Node (42%)
* **name**
* **description**
* async
* **action**
* script
* create-timer
* cancel-timer
* mail 
* **event**
* exception-handler
* timer
* **transition**

## Task-node (45%)
* **name**
* create-tasks
* end-tasks
* signal
* async
* **task**
* **description**
* **event**
* exception-handler
* timer
* **transition**

## Super-state
* name
* description
* async
* event
* exception-handler
* timer
* transition

## Process-state (50%)
* **name**
* binding
* async
* **sub-process**
* _variable_ (50%)
* **description**
* **event**
* exception-handler
* timer
* **transition**

## Fork (38%)
* **name**
* async
* script
* **description**
* event 
* exception-handler
* timer
* **transition**

## Join (43%)
* **name**
* async
* **description**
* event
* exception-handler
* timer
* **transition**

## Decision (50%)
* **name**
* expression
* async
* **description**
* **handler**
* event
* exception-handler
* **transition**

## End-state (40%)
* **name**
* end-complete-process
* **description**
* event
* exception-handler

## Mail-node
* name
* async
* template
* actors
* to
* subject
* text
* description
* event
* exception-handler
* timer
* transition

## Task (23%)
* **name**
* blocking
* signalling
* **description**
* duedate
* swimlane
* priority
* notify
* **assignment**
* controller
* event
* timer
* reminder 
