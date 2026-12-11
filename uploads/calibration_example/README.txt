PBx-A1 Calibration Example — assets folder
==========================================

Reference assets linked from EN/07_calibration.html and CN/07_calibration.html.

Workflow philosophy
-------------------
PBx-A1 uses CAD-based extrinsics measurement + Fixposition's
on-road auto-calibration. The four extrinsics classes are:

  1. GNSS antenna positions  -> customer CAD + physical re-measure
  2. IMU<->camera extrinsics -> customer CAD initials; FP auto-cal on the road:
                                * camera intrinsics    auto OK
                                * cam-to-IMU rotation  auto OK
                                * cam-to-IMU translation  CAD-locked (auto-cal TBD)
  3. Multi-camera stereo     -> bracket-fixed baseline; orientation auto, translation CAD
  4. Wheel-odometer          -> CAD + closed-loop drive to tune radius

NO Kalibr / AprilGrid / target-board capture is required for the
PBx-A1's own four classes — this is documented in full on page 07.
(Target boards may still be needed for OTHER sensors in the customer's
full integration stack — e.g. LiDAR-cam co-calibration — but that is
outside the scope of the PBx-A1 page.)

Files referenced from page 07
-----------------------------
  pbx_extrinsics_example.yaml             - production-grade Fixposition YAML (worked example)
  robot_urdf_example.urdf.xacro           - companion URDF (vrtk_link / base_link tree)
  cad_right_view.jpg                      - CAD right-view (+4.87 deg board pitch visible)
  cad_bottom_view.jpg                     - CAD bottom-view (GNSS / stereo baselines)
  oem_board_install_photo.png             - real board install with IMU position marked
  extrinsics_table_reference.png          - all-7-sensor nominal->actual conversion table (legacy
                                            screenshot; the live HTML table on page 07 supersedes it)
  fixposition_autocal_townhall_2026_05.pdf - Fixposition 2026-05 town hall (auto-calibration section)
  PBx-A1_Quick_Start_Guide.html           - Fixposition Quick Start (coord-frame reference)

  softbank_fig2_install.png               - Fig 2 typical installation
  softbank_fig3_dual_camera.png           - Fig 3 dual-camera detach
  softbank_fig4_coord_frame.png           - Fig 4 board face X/Y/Z reference
  softbank_fig10_antenna_extrinsics.png   - Fig 10 antenna extrinsics web-UI screenshot
  softbank_fig15_velocity_centre_offset.png - VRTK <-> vehicle frame illustration
  townhall_camera_autocal.png             - town hall slide: camera auto-cal can/can't
  townhall_gnss_fusion_improvements.png   - RTK + tight-coupling fusion before/now
  townhall_rd_highlights.png              - R&D highlights slide
  townhall_p21.png / townhall_p22.png     - additional town-hall slides

The 07 page also bundles the six headline files (YAML, URDF, two CAD views,
town hall PDF, Quick Start HTML) into a single downloadable ZIP via the green
"Download all" button at the bottom of the page.

CN:
本文件夹收的是 07 标定页引用的所有实战素材。PBx-A1 自身四类外参全部按
"CAD + Fixposition 路跑自标定"路线 — 不需要 Kalibr / AprilGrid 等靶标板流程。
靶标板只在 LiDAR-cam 等其它传感器对齐时才用得到（属于客户整车集成的范围，
不在 PBx-A1 页面覆盖）。

文件名约定：原始 case-study SN (xf-a0e400 / MP001) 已经从交付文件名里
去掉，统一改成 pbx_extrinsics_example.yaml / robot_urdf_example.urdf.xacro 等
中性名字。文件内部的 SN 和数据仍是真实工程平台的数据，可直接当方法 + 数值
参考。
