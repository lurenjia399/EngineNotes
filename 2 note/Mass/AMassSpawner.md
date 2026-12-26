```cpp
/*
注册 RegisterEntityTemplates
*/
void AMassSpawner::PostRegisterAllComponents()
{
	Super::PostRegisterAllComponents();

	if (HasAnyFlags(RF_ClassDefaultObject) == false)
	{
		UWorld* World = GetWorld();
		if (GEngine->GetNetMode(GetWorld()) == NM_Client)
		{
			UMassSpawnerSubsystem* MassSpawnerSubsystem = UWorld::GetSubsystem<UMassSpawnerSubsystem>(World);
			if (MassSpawnerSubsystem)
			{
				RegisterEntityTemplates();
			}
			else
			{
				FWorldDelegates::OnPostWorldInitialization.AddUObject(this, &AMassSpawner::OnPostWorldInit);
			}
		}
	}
}
```

```cpp
void AMassSpawner::BeginPlay()
{
	Super::BeginPlay();
	const ENetMode NetMode = GEngine->GetNetMode(GetWorld());
	if (bAutoSpawnOnBeginPlay && NetMode != NM_Client)

	{
		const UMassSimulationSubsystem* MassSimulationSubsystem = 
			UWorld::GetSubsystem<UMassSimulationSubsystem>(GetWorld());
		if (MassSimulationSubsystem == nullptr 
			|| MassSimulationSubsystem->IsSimulationStarted())
		{
			DoSpawning();
		}
		else
		{
			SimulationStartedHandle = 
				UMassSimulationSubsystem::GetOnSimulationStarted().AddLambda(
				[this](UWorld* InWorld)
				{
					UWorld* World = GetWorld();
	
					if (World == InWorld)
					{
						DoSpawning();
					}
				});
		}
}
```


```cpp
void AMassSpawner::DoSpawning()
{
	// 调用 FMassSpawnDataGenerator 来生成
	for (FMassSpawnDataGenerator& Generator : SpawnDataGenerators)
	{
		if (Generator.GeneratorInstance)
		{
			const float ProportionRatio = FMath::Min(
				Generator.Proportion / ProportionRemaining, 1.0f);
			const int32 SpawnCount = FMath::CeilToInt(
				static_cast<float>(SpawnCountRemaining) * ProportionRatio);
			
			FFinishedGeneratingSpawnDataSignature Delegate = 
				FFinishedGeneratingSpawnDataSignature::CreateUObject(
				this, &AMassSpawner::OnSpawnDataGenerationFinished, &Generator);
			Generator.GeneratorInstance->
				Generate(*this, EntityTypes, SpawnCount, Delegate);
			SpawnCountRemaining -= SpawnCount;
			ProportionRemaining -= Generator.Proportion;
		}
	}
}
```

DoSpawning之后生成数据构建完成
```cpp
void AMassSpawner::OnSpawnDataGenerationFinished(TConstArrayView<FMassEntitySpawnDataGeneratorResult> Results, FMassSpawnDataGenerator* FinishedGenerator)
{
	AllGeneratedResults.Append(Results.GetData(), Results.Num());
	SpawnGeneratedEntities(AllGeneratedResults);
	AllGeneratedResults.Reset();
}

void AMassSpawner::SpawnGeneratedEntities(
	TConstArrayView<FMassEntitySpawnDataGeneratorResult> Results)
{
	// 根据Result，执行SpawnEntities方法，创建Entities
	for (const FMassEntitySpawnDataGeneratorResult& Result : Results)
	{
		FSpawnedEntities& SpawnedEntities = 
			AllSpawnedEntities.AddDefaulted_GetRef();
		SpawnedEntities.TemplateID = EntityTemplate.GetTemplateID();
		SpawnerSystem->SpawnEntities(
			EntityTemplate.GetTemplateID(), 
			Result.NumEntities, 
			Result.SpawnData, 
			Result.SpawnDataProcessor, 
			SpawnedEntities.Entities);
		TotalNum += SpawnedEntities.Entities.Num();
	}
	
	// 创建PostSpawnProcessor
	for (const FMassEntitySpawnDataGeneratorResult& Result : Results)
	{
		for (const TSubclassOf<UMassProcessor>& ProcessorClass : Result.PostSpawnProcessors)
		{
			if (AddedProcessorClasses.Contains(ProcessorClass) == false)
			{
				if (UMassProcessor* Processor = 
					GetPostSpawnProcessor(ProcessorClass))
				{
					Processors.Add(Processor);
				}
				AddedProcessorClasses.Add(ProcessorClass);
			}
		}
	}
	
	// 执行一次PostSpawnProcessor的Execute
	if (Processors.Num() > 0)
	{
		FMassEntityManager& EntityManager = UE::Mass::Utils::GetEntityManagerChecked(*World);
		FMassProcessingContext ProcessingContext(EntityManager, /*TimeDelta=*/0.0f);

		// gather freshly spawned entities
		TArray<FMassEntityHandle> AllEntities;
		AllEntities.Reserve(TotalNum);
		
		for (int32 Index = StartIndex; Index < AllSpawnedEntities.Num(); ++Index)
		{
			AllEntities.Append(AllSpawnedEntities[Index].Entities);
		}

		// create entity collections and run Processors on them. 
		TArray<FMassArchetypeEntityCollection> EntityCollections;
		UE::Mass::Utils::CreateEntityCollections(EntityManager, AllEntities, FMassArchetypeEntityCollection::NoDuplicates, EntityCollections);
		UE::Mass::Executor::RunProcessorsView(Processors, ProcessingContext, EntityCollections);
	}
	
	// 广播事件
	OnSpawningFinishedEvent.Broadcast();
}
```
