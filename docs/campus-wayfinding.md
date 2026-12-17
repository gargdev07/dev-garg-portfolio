# CampusWayfinderXR

## Contribution within the university team

CampusWayfinderXR is part of the [collaborative NMIMS research repository](https://github.com/gargdev07/NMIMS-MPSTME-IVRAR-2026). My recorded contributions include the mobile navigation foundation, pose-driven guidance, navigation telemetry, kiosk handoff and spatial route metrics. The linked commits provide the contribution record. The wider project belongs to the team.

## Navigation design

The navigation controller consumes a route and a pose provider. It tracks the active waypoint and emits events for arrival, floor transitions, completion and reset. Guidance components use the current pose to update direction and floor indicators. The Quest project also includes a walkable-grid route planner and kiosk flow.

```mermaid
flowchart LR
  Route[Route provider] --> Controller[Navigation controller]
  Pose[Pose provider] --> Controller
  Controller --> Guidance[Direction and floor guidance]
  Controller --> Events[Waypoint and arrival events]
  Events --> Overlay[Navigation overlay and telemetry]
  Grid[Quest walkable grid] --> Route
```

## Source and validation evidence

- [Mobile AR navigation foundation](https://github.com/gargdev07/NMIMS-MPSTME-IVRAR-2026/commit/65b1ae21) includes the controller, waypoint, pose adapter, direction and floor components, and a test scene.
- [Navigation analytics](https://github.com/gargdev07/NMIMS-MPSTME-IVRAR-2026/commit/9e6ebb26) adds telemetry infrastructure.
- [Quest project](https://github.com/gargdev07/NMIMS-MPSTME-IVRAR-2026/commit/06706254) and [kiosk handoff](https://github.com/gargdev07/NMIMS-MPSTME-IVRAR-2026/commit/3b162962) document the VR implementation.
- [Spatial routing metrics](https://github.com/gargdev07/NMIMS-MPSTME-IVRAR-2026/commit/dd040262) and [validation tooling](https://github.com/gargdev07/NMIMS-MPSTME-IVRAR-2026/commit/5cdc737d) provide analysis and self-test code. The self-test exercises destination selection, guidance and arrival in Play mode.

## Local inspection

The team’s `Unity_Quest_Campus` project specifies Unity **6000.5.5f1**, AR Foundation **6.6.2**, OpenXR **1.18.0** and Meta XR Core **207.0.1** in its project files. Open that folder in the matching Unity Editor and allow its package manager to resolve the manifest, including the Meta registry. Inspect the campus scene and the `S014/Self test` editor command in Play mode. The mobile foundation also includes `Assets/S014_MobileAR/Test/S014_Navigation_Test.unity` in the group folder.

Quest device testing requires compatible Meta hardware and Android build tooling. Mobile pose integration depends on a supported pose source and browser or device. I have not independently verified a current device build or the team’s deployment. No team screenshots, footage or research materials are reproduced here.
