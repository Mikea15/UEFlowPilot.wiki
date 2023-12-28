# Overview of how FlowPilot executed code.

## Node Hierarchy
![image](https://github.com/Mikea15/UEFlowPilot/assets/1379861/5a01c03e-3218-4a3a-88db-5b68e56a1768)

## FlowPilot Asset
![image](https://github.com/Mikea15/UEFlowPilot/assets/1379861/29e994d8-36c9-4c13-b465-c340203e6258)

Defines a set of FlowPilot Task nodes to be executed by a FlowPilotComponent

## FlowPilot TaskNode
![image](https://github.com/Mikea15/UEFlowPilot/assets/1379861/b7023dca-e984-4ec0-bff5-e5752d32d88b)

Defines gameplay behavior. Has many execution points that can be overriden. Can call FPInstantNodes _**on Enter**_ and _**on Exit**_.

## FlowPilot InstantNode
![image](https://github.com/Mikea15/UEFlowPilot/assets/1379861/7ebfa282-d7b8-4f66-8a06-426c83588e49)

Has one entry point to execute code.

## Components
![image](https://github.com/Mikea15/UEFlowPilot/assets/1379861/f2fd421f-4709-4c10-8d94-369a37a836a5)

- _**FlowPilotComponent:**_ executes the FlowPilot asset given a set of options.
- **_FlowPilotSubsystem:_** handles global flow pilot systems, like actor reference caching, debug, etc.


