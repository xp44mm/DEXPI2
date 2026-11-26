# PipingNodeOwner 继承链

来源：Dexpi2.Cpp\dexpi2.hpp（namespace dexpi2::plant::piping，DEXPI 2.0 抽象类）
统计：直接子类 4 个，全部子类 65 个（含间接继承），总计 66 个类。

```
PipingNodeOwner
├── PipeOffPageConnector
│   ├── FlowInPipeOffPageConnector
│   └── FlowOutPipeOffPageConnector
├── PipingComponent
│   ├── CheckValve
│   │   ├── GlobeCheckValve
│   │   └── SwingCheckValve
│   ├── InlineMeasuringElement
│   │   ├── ElectromagneticFlowMeter
│   │   ├── FlowMeasuringElement
│   │   ├── FlowNozzle
│   │   ├── MassFlowMeasuringElement
│   │   ├── PositiveDisplacementFlowMeter
│   │   ├── TurbineFlowMeter
│   │   ├── VariableAreaFlowMeter
│   │   ├── VenturiTube
│   │   └── VolumeFlowMeasuringElement
│   ├── OperatedValve
│   │   ├── AngleBallValve
│   │   ├── AngleGlobeValve
│   │   ├── AnglePlugValve
│   │   ├── AngleValve
│   │   ├── BallValve
│   │   ├── ButterflyValve
│   │   ├── GateValve
│   │   ├── GlobeValve
│   │   ├── NeedleValve
│   │   ├── PlugValve
│   │   └── StraightwayValve
│   ├── PipeFitting
│   │   ├── BlindFlange
│   │   ├── ClampedFlangeCoupling
│   │   ├── Compensator
│   │   ├── ConicalStrainer
│   │   ├── Flange
│   │   ├── FlangedConnection
│   │   ├── Funnel
│   │   ├── Hose
│   │   ├── IlluminatedSightGlass
│   │   ├── InLineMixer
│   │   ├── LineBlind
│   │   ├── Penetration
│   │   ├── PipeCoupling
│   │   ├── PipeFlangeSpacer
│   │   ├── PipeFlangeSpade
│   │   ├── PipeReducer
│   │   ├── PipeTee
│   │   ├── RestrictionOrifice
│   │   ├── Sensorwell
│   │   ├── SightGlass
│   │   ├── Silencer
│   │   ├── SteamTrap
│   │   ├── Strainer
│   │   └── VentLine
│   └── SafetyValveOrFitting
│       ├── BreatherValve
│       ├── FlameArrestor
│       ├── RuptureDisc
│       ├── SpringLoadedAngleGlobeSafetyValve
│       └── SpringLoadedGlobeSafetyValve
├── PropertyBreak
└── Nozzle
    ├── AccessNozzle
    ├── InstrumentNozzle
    └── ProcessNozzle
```
