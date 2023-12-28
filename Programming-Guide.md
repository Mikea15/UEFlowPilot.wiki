# FlowPilot Task Node
Each TaskNode will finish when its `Tick()` method returns anything different than `EFPNodeREsult::InProgress`. If you don't override `FPTaskNode::Tick()`, the task will automatically `Succeed` after entering. If you need to wait, you have to override this method, and return your own value. See `FPTask_Delay` or other for reference.

## FlowPilot Node Implementable Methods
See [FlowPilot Architecture](https://github.com/Mikea15/UEFlowPilot/wiki/Flow-Pilot-Architecture) page for lifecycle reference.

### UFPNode Interface
```cpp
// UFPNode
// One time setup at the start of the FlowPilot Execution.
virtual void Setup(FFlowContext* InContext);

#if !UE_BUILD_SHIPPING && !UE_BUILD_TEST
// Describes debug output for node. 
virtual void GetRuntimeDescription(TArray<FString>& OutLines) const {};
#endif
//~UFPNode
```
This is called once at the start of FlowPilot execution, for all Tasks in the FlowPilot Asset.

### UFPTaskNode Interface
```cpp
// UFPTaskNode
// Called when starting this Node. Returns true on success
virtual bool Enter();
// Called on Tick. Will success automatically if not implemented by Child classes
virtual EFPNodeResult Tick(float DeltaTime);
// Called when Tick returns Succeeds
virtual void Exit();
// Called when FlowPilotComponent calls Abort.
virtual void Abort();

// !! Implement if Task has Child TaskNodes !!
// Returns true if has ChildNodes
virtual bool HasChildNodes() const { return false; }
// Returns the list of ChildNodes
virtual void GetChildNodes(TArray<TObjectPtr<UFPTaskNode>>& OutChildNodes) PURE_VIRTUAL(,)
// Returns the number of ChildNodes
virtual uint32 GetNumChildNodes() const { return 0; }
//~UFPTaskNode
```

### FlowPilot Instant Node
```cpp
// UFPInstantNode
// Called when FPTaskNode calls OnExit or OnEnter
virtual void Execute() {};
//~UFPInstantNode
```

# New FlowPilot Task Node Class
Example "Open Door" interation
```cpp
UCLASS(DisplayName="Interaction | Open Door")
class MYGAME_API UFPTask_OpenDoor : public UFPTaskNode
{
	GENERATED_BODY()
	
public:
	UFPTask_OpenDoor();
	
	virtual void Setup(FFlowContext* InContext) override;
	virtual bool Enter() override;

protected:
	// First Actor Tag
	UPROPERTY(EditAnywhere, Category = "Flow Pilot")
	FFlowActorReference ActorReference;

private:

};
```
This Task doesn't tick and will return Success automatically after `Enter()` is called, on the next `Tick` frame.

Example Implementation:
```cpp
bool UFPTask_OpenDoor::Enter()
{
	AActor* Actor = FindActor(ActorReference);
	if (!IsValid(Actor))
	{
		return false;
	}

	ASingleDoor* SingleDoor = Cast<ASingleDoor>(Actor);
	if(!IsValid(SingleDoor))
	{
		return false;
	}
	
	return SingleDoor->OpenDoor(GetFlowOwningActor());
}
```


# New Blueprint based FlowPilot Class
To make a new FlowPilot Class in Blueprint.

1. Create new Blueprint.
2. Select `FPTask_BlueprintBase` or `FPInstant_BlueprintBase`

![image](https://github.com/Mikea15/UEFlowPilot/assets/1379861/5fcea3ab-058d-47d3-ba5d-cc3f2cd7ec7b)

3. Implement needed virtual methods with implementation details.

![image](https://github.com/Mikea15/UEFlowPilot/assets/1379861/bc0fbc1a-6b6d-4fcc-855d-23b22fae5c78)

4. Add need variables. For example, you'll want to add `FFlowActorReferences` so that you can tap into the FlowPilot System, of finding actors on scene, track and finding them via GameplayTags.

![image](https://github.com/Mikea15/UEFlowPilot/assets/1379861/a1235b8c-edb9-42d5-ae3e-3c3da1f71206)

Example implemetation of Turning an Array of Lights On/Off
![image](https://github.com/Mikea15/UEFlowPilot/assets/1379861/3f3f3333-bcb6-45fb-81f3-61258554023f)

4.1 (Optional) Implement Tick Method.

![image](https://github.com/Mikea15/UEFlowPilot/assets/1379861/7570784d-274e-476f-81c6-c802a3d357fa)

5. Setup and Profit

![image](https://github.com/Mikea15/UEFlowPilot/assets/1379861/3f44e1c0-d70e-488d-bbe7-cd78f242328e)




