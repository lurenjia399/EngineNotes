# 红绿灯

##  UMassTrafficIntersectionSpawnDataGenerator
```cpp
// 每个交叉区域都会创建出一个entity
void UMassTrafficIntersectionSpawnDataGenerator::Generate() const
{
	FMassEntitySpawnDataGeneratorResult Result;
	Result.SpawnData.InitializeAs<FMassTrafficIntersectionsSpawnData>();
	FMassTrafficIntersectionsSpawnData& IntersectionsSpawnData = Result.SpawnData.GetMutable<FMassTrafficIntersectionsSpawnData>();
	
	// 实际创建SpawnData方法
	Generate(QueryOwner, EntityTypes, Count, IntersectionsSpawnData);

	// 创建entity
	Result.NumEntities = IntersectionsSpawnData.IntersectionFragments.Num();
	Result.EntityConfigIndex = IntersectionEntityConfigIndex;
	Result.SpawnDataProcessor = 
		UMassTrafficInitIntersectionsProcessor::StaticClass();
	
	FinishedGeneratingSpawnPointsDelegate.Execute(MakeArrayView(&Result, 1));
}
```

```cpp
void UMassTrafficIntersectionSpawnDataGenerator::Generate(
	UObject& QueryOwner, 
	TConstArrayView<FMassSpawnedEntityType> EntityTypes, 
	int32 Count, 
	FMassTrafficIntersectionsSpawnData& OutIntersectionsSpawnData) const
{
	// 遍历TrafficLane
	for (const FZoneGraphTrafficLaneData& TrafficLaneData : 
		TrafficZoneGraphData.TrafficLaneDataArray)
	{
		// 一个zone对应一个IntersectionFragment也对应一个IntersectionDesc。如果车道是交叉车道，直接创建Intersection。
		if (TrafficLaneData.ConstData.bIsIntersectionLane 
			&& !MassTrafficSettings->CloseTrafficLaneFilter.Pass(LaneData.Tags))
		{
			const int32 IntersectionZoneIndex = LaneData.ZoneIndex;
			FindOrAddIntersection();
		}
		// 如果当前车道不是交叉车道，但是是最右侧车道。
		else if (TrafficLaneData.bIsRightMostLane)
		{
			if(车道的OutgoingLane是交叉车道)
			{
				// 为交叉车道的IntersectionDesc添加一条Side。
				
				if(车道的相邻车道有Split类型的)
				{
					//1 把当前车道的所有下一条车道添加到side中
					//2 把当前车道链接的交叉车道的下一条道添加到side中
				}
				else
				{
					//1 把当前车道的所有下一条车道添加到side中
					//2 继续遍历当前车道的左车道，把左车道下一条道添加到side中
				}
			}
		}
		
		UE::MassTraffic::FMassTrafficBasicHGrid IntersectionSideHGrid;
		{
			// 构建红绿灯的cell，key是红绿灯数组索引
		}
		UE::MassTraffic::FMassTrafficBasicHGrid 
			CrosswalkLaneMidpoint_HGrid(100.0f);
		{
			// 构建人行道的cell，key是CrosswalkLane的索引
		}
		// 构建交叉路口
		for (FMassTrafficIntersectionFragment& IntersectionFragment : 
			OutIntersectionsSpawnData.IntersectionFragments)
		{
			// 1 确定交叉路口中点，用来找人行道
			// 2 重新排序交叉路口的side，沿顺时针顺序
			// 3 遍历交叉路口，找到隐藏出口
			// 4 找到路口side的人行道，人心道的incoming为CrosswalkWaitingLane
			// 5 遍历side，找到红绿灯记录到side中
			IntersectionDetail->Build();
		}
		// 遍历IntersectionFragments
		for (FMassTrafficIntersectionFragment& IntersectionFragment : 
			OutIntersectionsSpawnData.IntersectionFragments)
		{
			// 如果只有这个交叉路口只有两个边，说明是直行的有两个红绿灯
			if (IntersectionDetail->Sides.Num() == 2 )
			{
				// 添加一个周期，让两边的车道通过。就是把边上记录的车道添加到周期中
				// 在添加一个周期，让两边的人行道通过。就是把人行道添加到周期中
			}
			// 不止两条边，并且有红绿灯
			else if (IntersectionDetail->bHasTrafficLights)
			{
				// 遍历每天边，为每条边都添加一个车辆通过的周期
				// 在添加一个周期，让每条边上的人行道通过
			}
			// 不止两条边，没有红绿灯
			else if (!IntersectionDetail->bHasTrafficLights)
			{
				// 遍历每天边，为每条边都添加一个车辆通过的周期
				// 在添加一个周期，让每条边上的人行道通过
			}
		}
	}
}
```
## UMassTrafficInitIntersectionsProcessor

```CPP
1 通过FMemory::Memswap方法将FMassTrafficIntersectionsSpawnData中的数据都交换到FMassTrafficIntersectionFragment中
2 RestartIntersection 重新开始交叉路口，初始化状态
3 RegisteredTrafficIntersections 注册这个map，key是ZoneIndex,value是Intersection这个entity
```

## UMassTrafficUpdateIntersectionsProcessor
```cpp
if(当前周期的剩余时间 > 0)
{
	if(当前交叉路口不会通行行人，车辆)
	{
		直接设置周期剩余时间为负的
	}
	else if(有红绿灯)
	{
		if(当前交叉路口的当前周期上的车道和人行道都没有车没有人
			&& 没有车在等待使用当前交叉路口
			&& 当前交叉路口没有放行的人行道
			&& 当前交叉路口剩余时间 > 路口准备关闭时间)
		{
			这个周期剩余时间 = 路口准备关闭时间 - 帧长
		}
	}
	// 更新当前周期的红绿灯,设置红绿灯的状态
	UpdateTrafficLightsForCurrentPeriod();
	// 减少当前周期剩余时间
	IntersectionFragment.PeriodTimeRemaining = 
		IntersectionFragment.PeriodTimeRemaining - CountDownSpeedSeconds;
}
if(0 < 当前周期剩余时间 <= 路口准备关闭时间)//黄灯
{
	// 设置当前路口车道为准备关闭，人行道不管，也就是黄灯
	IntersectionFragment.ApplyLanesActionToCurrentPeriod(
		EMassTrafficPeriodLanesAction::SoftPrepareToClose,
		EMassTrafficPeriodLanesAction::None,
		&MassCrowdSubsystem, false);
	// 更新当前红绿灯状态
	IntersectionFragment.UpdateTrafficLightsForCurrentPeriod();
}
if(当前周期剩余时间 <= 0 && 老的当前周期剩余时间 > 0)//红灯
{
	// 设置当前路口车道为关闭，人行道关闭
	IntersectionFragment.ApplyLanesActionToCurrentPeriod(
		EMassTrafficPeriodLanesAction::SoftClose, 
		EMassTrafficPeriodLanesAction::HardClose,
		&MassCrowdSubsystem, false);
	// 更新红绿灯状态
	IntersectionFragment.UpdateTrafficLightsForCurrentPeriod();
	IntersectionFragment.PedestrianLightsShowStop();
	// 路口关闭了，就遍历下一个路口
	continue;
}
if(当前周期剩余时间 <= 0 && 老的当前周期剩余时间 <= 0)//应该是绿灯
{
	if(HighLod && 路口车道有车辆要通过)
	{
		1 设置
		continue;
	}
	// 推进到下一周期
	IntersectionFragment.AdvancePeriod();
	// 设置路口车道，人行道的状态
	IntersectionFragment.ApplyLanesActionToCurrentPeriod(
		VehicleLanesAction, PedestrianLanesAction,
		&MassCrowdSubsystem, false);
	// 更新红绿灯
	IntersectionFragment.UpdateTrafficLightsForCurrentPeriod();
	// 更新当前周期剩余时间，在前边刚推进到下一周期了
	IntersectionFragment.AddTimeRemainingToCurrentPeriod();
}
```

## MassTrafficLightVisualizationProcessor.cpp
```cpp
1 UMassTrafficIntersectionLODCollectorProcessor 用父类LodCollector
2 UMassTrafficIntersectionVisualizationLODProcessor 用父类计算LOD
3 UMassTrafficLightVisualizationProcessor 用父类创建红绿灯Actor
4 UMassTrafficLightUpdateCustomVisualizationProcessor 根据actor还是ISM改变外观
```
## ApplyLanesActionToCurrentPeriod
```cpp
void FMassTrafficIntersectionFragment::ApplyLanesActionToCurrentPeriod(
	const EMassTrafficPeriodLanesAction VehicleLanesAction,
	const EMassTrafficPeriodLanesAction PedestrianLanesAction,
	UMassCrowdSubsystem* MassCrowdSubsystem,
	const bool bForce) 
{
	// 在工作线程执行，会根据参数，直接设置LaneState
	if (PedestrianLanesAction == EMassTrafficPeriodLanesAction::Open)
	{
		MassCrowdSubsystem->SetLaneState(
			LaneHandle, ECrowdLaneState::Opened);			
	}
	else if (PedestrianLanesAction == EMassTrafficPeriodLanesAction::HardClose 
		|| PedestrianLanesAction == EMassTrafficPeriodLanesAction::SoftClose)
	{
		MassCrowdSubsystem->SetLaneState(
			LaneHandle, ECrowdLaneState::Closed);			
	}
}

bool UMassCrowdSubsystem::SetLaneState(const FZoneGraphLaneHandle LaneHandle, ECrowdLaneState NewState)
{
	if (!LaneHandle.IsValid())
	{
		return false;
	}
	
	FZoneGraphCrowdLaneData* CrowdLaneData = GetMutableCrowdLaneData(LaneHandle);
	const bool bSuccess = CrowdLaneData != nullptr;
	if (bSuccess)
	{
		// 直接设置Annotation
		CrowdLaneData->SetState(NewState);
		ZoneGraphAnnotationSubsystem
			->SendEvent(FZoneGraphCrowdLaneStateChangeEvent(LaneHandle, NewState));
	}
	return bSuccess;
}
```

# 变道
```cpp
1 UMassTrafficLaneChangingProcessor 来开启变道流程，选择目标车道，将车直接Teleport到目标车道，计算出变道开始位置，变道结束位置。
2 UMassTrafficVehicleControlProcessor SimpleVehicle计算目标速度，PIDVehicle计算油门刹车转向值，SimpleVehicle就是那些ISM车，PIDVehicle就是Actor车其中LowActor是mass模拟物理，HightActor是走VehicleMovementComp的真实物理。如果是PIDVehicle在变道过程中，就会将前瞻点设为变道位置，计算出Steering设置到PIDFragment中，真正用到这个Steering的是HighActor
3 UMassTrafficChooseNextLaneProcessor 选择下一条车道，就是当前车道走完了需要进入的车道，变道过程中没用
4 UMassTrafficInterpolationProcessor SimpleVehicle的变道插值过程，改变车的Transform，如果在开始变道后，车上的数据就已经在目标车道了，这里需要将Transform根据变道进度插值，模拟车变道的移动
5 UMassTrafficVehiclePhysicsProcessor包含PIDVehicle的变道插值过程，根据车道点的信息插值出车的理想位置，如果需要变道在计算出变道的位置，然后根据物理模拟修正位置。根据计算出的位置和上一帧的位置，计算出速度
6 UMassTrafficActorVehiclePhysicsProcessor HightActor会在这个里将刹车油门转向设置到VehicleMovementComp中
```
