PBx-A1 Calibration Example 2 — Rugged Box build
================================================

Companion folder to calibration_example/ (MP001 mower). This is the
second standard worked example shipped with the PBx-A1 reference
design: a compact rugged-box build (PBX SN xf-a0dbd8) used to
demonstrate the "minimum-delta YAML" pattern that should be the
default approach on every customer platform.

Why two examples
----------------
MP001 mower (calibration_example/, SN xf-a0e400)
  -> full-stack integration walk-through: coordinate convention,
     board-mounting tilt, 7-sensor nominal->actual table, GNSS
     baseline, wheel-odo, URDF integration, self-check.

Rugged box (this folder, SN xf-a0dbd8)
  -> minimum-delta YAML pattern: auto-calibrate once, then edit ONLY
     the IMU1<->CAM1 and IMU1<->CAM2 translations against CAD; leave
     intrinsics, Euler angles, dt and the chassis VRTK offset alone.

On any new customer platform: take the methodology from MP001, take
the YAML editing pattern from the rugged box.

Files in this folder
--------------------
  ruggedbox_extrinsics_example.yaml   - the worked example YAML
                                        (CAM positions re-locked
                                        against CAD; everything else
                                        carried from the source)
  ruggedbox_frame.png                 - rugged-box CAD frame
                                        (128.56 / 89.68 / 23.5 mm)
  xf-a0dbd8_tfs.yaml                  - the original source YAML
                                        (freshly auto-calibrated, as
                                        delivered by Fixposition) -
                                        kept for diffing against the
                                        worked-example YAML

CAD lever-arms used
-------------------
  IMU1 -> CAM1 (left  eye):  (+0.12856, -0.08968, +0.0235) m
  IMU1 -> CAM2 (right eye):  (+0.12856, +0.08968, +0.0235) m
  Stereo baseline:           179.36 mm  (symmetric in y)
  IMU -> camera centre dist: ~ 156 mm   (very compact lever-arm)

The 07 page (EN + CN) embeds this CAD frame, walks through the YAML
diff, and bundles both YAMLs + the CAD frame into the page's one-click
ZIP at the bottom.

CN:
本文件夹是 calibration_example/ 的姊妹示例 — PBx-A1 参考设计标配的
第二个工程案例：紧凑型 rugged box（PBX SN xf-a0dbd8），用来演示
"minimum-delta YAML 套路" — 这是落地任何客户平台时应当采取的默认动作。

为什么有两个案例
  MP001 mower（calibration_example/，SN xf-a0e400）
    -> 完整全栈集成走查：坐标系约定、板装倾角、7 传感器换算表、
       GNSS 基线、轮速、URDF 集成、自查清单。
  Rugged box（本文件夹，SN xf-a0dbd8）
    -> minimum-delta YAML：先自标定一次，然后只按 CAD 改 IMU1<->CAM1
       和 IMU1<->CAM2 的平移，其它字段（内参、phi、dt、VRTK）不动。

新平台落地：方法学抄 MP001，YAML 套路抄 rugged box。
