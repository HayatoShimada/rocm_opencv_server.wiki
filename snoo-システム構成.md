# snoo システム構成

臆病な猫 snoo の遊び相手になるロボットカー（PiCar-X）と、GPU サーバー（home-linux）の構成。
車の側は [snoo_trucar](https://github.com/HayatoShimada/snoo_trucar)、サーバーの側はこのリポジトリ。

## 全体図

```mermaid
flowchart LR
  subgraph PI["PiCar-X（Raspberry Pi 4・snoo_trucar）"]
    CAM["カメラ OV5647<br/>640x480・最大 60 fps<br/>首（パン・チルト）"]
    US["超音波（前 ±15°）"]
    CTRL["制御 1 kHz<br/>推定（カルマン）・行動<br/>watch / keep / follow / explore"]
    GUARD["安全の層<br/>近づかない・下がる・遊びは 3 分"]
    ACT["サーボ・モーター<br/>書き込み 200 Hz"]
    EXP["探索<br/>止まって撮る → 送る → 1 歩"]
    CAM --> CTRL
    US --> CTRL
    CTRL --> GUARD --> ACT
    EXP --> CTRL
  end

  subgraph SRV["home-linux（RX 7900 XTX・ROCm）"]
    DET["検出サーバー :8710/udp（Docker）<br/>RT-DETR（猫）→ CLIP（snoo らしさ）<br/>走行中は clear_cm（前の空き）"]
    REC[("録画<br/>data/snoo_rec")]
    MAP["地図のサーバー :8720/http<br/>VGGT → 床・縮尺 → 5 cm 格子<br/>Next-Best-View → 次の 1 歩"]
    SESS[("セッション<br/>data/snoo_map/sessions")]
    SIM["MuJoCo シミュレーター<br/>部屋・車・snoo の可視化"]
    OFF["オフラインの学習<br/>Clef → CLIP（蒸留）<br/>DeepLabCut（関節）"]
    DET --> REC
    MAP --> SESS
    SESS --> SIM
    REC --> OFF
  end

  CAM -- "JPEG＋SNO2 ヘッダー（UDP・毎フレーム）" --> DET
  DET -- "JSON：猫の箱・snoo・clear_cm" --> CTRL
  EXP -- "station（画像＋scan.json・HTTP）" --> MAP
  MAP -- "move / reverse / segments / done" --> EXP
```

## 1 周の流れ（探索）

```mermaid
sequenceDiagram
  participant Pi as PiCar-X
  participant D as 検出サーバー
  participant M as 地図のサーバー
  loop 探索（電池・30 地点・行き場が無くなるまで）
    Pi->>Pi: 止まって首を振って撮る（チルト 2 段 × パン 5 方向）
    Pi->>M: POST /v1/snoo/map/station（画像・前の 1 歩・超音波・電池）
    M->>M: VGGT（近くの 6 地点）→ 格子 → 次に撮る位置
    M-->>Pi: 次の 1 歩（曲がる → まっすぐ／戻る／終わり）
    loop 走っている間（毎フレーム）
      Pi->>D: JPEG＋SNO2（ハンドル・速さ・首の向き）
      D-->>Pi: 猫の箱・snoo らしさ・clear_cm
      Pi->>Pi: 超音波・clear_cm・画像が動かない → 止まる
    end
  end
```

## 部品

| 部品 | 場所 | 中身 |
|---|---|---|
| 検出 | `app/snoo.py` | RT-DETR v2（COCO の cat）、CLIP ViT-B-16 で snoo の見本との近さ、約 5 ms |
| 前の空き | `app/clearance.py` | Depth Anything V2 Small（相対）＋ 床の見た目。通り道が画面に入らない・下がっているときは欄を載せない |
| 録画 | `app/snoo_record.py` | snoo が写っている間だけ、届いた JPEG をそのまま保存（10 枚/秒） |
| 地図 | `app/snoo_mapper.py` | 何地点かを VGGT でまとめ、床の平面とカメラの高さ（8 cm）から縮尺を決める |
| 次の 1 歩 | `app/roommap.py` | 占有格子・未探索の境目・Next-Best-View・前進の Dubins 経路・pure pursuit |
| 地図の API | `app/snoo_map_server.py` | ステーションを受けて次の 1 歩を返す。地図は `GET /v1/snoo/map/<session>/topdown.png` |
| シミュレーター | `app/snoo_sim.py` | MuJoCo に部屋・車・snoo を置いて探索を回し、動画にする |
| 関節 | `app/cat_pose.py` | DeepLabCut SuperAnimal-Quadruped（39 点） |
| 状態の蒸留 | `scripts/snoo_teacher.py` ほか | Clef（9B）の印を CLIP の小さな分類器に覚えさせる |

## 車の寸法

| | 値 | 出どころ |
|---|---|---|
| ホイールベース | 14.0 cm | cau-se/ARCHES-PiCar-X の URDF（Apache-2.0） |
| 最小回転半径 | 約 24 cm（計画では 26 cm） | 14.0 ÷ tan 30° |
| カメラの高さ | 8.0 cm | SD カードの長い辺 2.5 枚分 |
| 画角 | 横 54°・縦 約 42° | VGGT で推定 |
| 速さ | 速さ 1 あたり 約 1.7 cm/s | 実機の探索で VGGT の位置から |
