Here you will find an overview of the jPDL 3.2 supported elements and our progress with migration to BPMN2. 

* **Bold Faced** items are completed
* _Italics_ indicate in-progress, if possible with percentage to completion listed behind
* Normal texts is TODO.

## Process-defintion
* **name**
* **description**
* swimlane
* _start-state_ (50%)
* _node_ (33%)
* _task-node_ (36%)
* super-state
* _process-state_ (45%)
* _fork_ (25%)
* _join_ (29%)
* _decision_
* _end-state_
* mail-node
* action
* script
* create-timer
* cancel-timer
* mail
* _event_
* exception-handler
* _task_

## Start-state (50%)
* **name**
* description
* task
* **transition**
* **event**
* exception-handler

## Node (33%)
* **name**
* description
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

## Task-node (36%)
* **name**
* create-tasks
* end-tasks
* signal
* async
* **task**
* description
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

## Process-state (45%)
* **name**
* binding
* async
* **sub-process**
* _variable_ (50%)
* description
* **event**
* exception-handler
* timer
* **transition**

## Fork (25%)
* **name**
* async
* script
* description
* event 
* exception-handler
* timer
* **transition**

## Join (29%)
* **name**
* async
* description
* event
* exception-handler
* timer
* **transition**

## Decision
* **name**
* expression
* async
* description
* _handler_
* event
* exception-handler
* **transition**

## End-state
* **name**
* end-complete-process
* description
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

## Task
* name
* blocking
* signalling
* description
* duedate
* swimlane
* priority
* notify
* assignment
* controller
* event
* timer
* reminder 
