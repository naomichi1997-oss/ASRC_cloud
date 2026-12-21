# ミサイル処理の概要

この文書は、同梱シミュレータの第5回空戦 AI チャレンジ用モデルを対象に、発射から飛翔終了までの処理をソースコードに沿って整理したものです。ここでいう「命中」はシミュレータ上の判定です。

## 処理の流れ

1. **搭載と発射判定**: 機体は初期弾数ぶんの `Missile` を生成し、発射前は機体に束縛します。`WeaponController` は残弾、目標トラック、射程や機軸からの角度を確認します。第5回モデルでは `enable_loal=true`、`enable_utdc=true`、`enable_takeover_guidance=true` です。発射時には対象弾へ `launch` と `target` を通信し、残弾を 1 減らして `Shot` イベントを発生させます。([Fighter.cpp](simulator_dist/simulator/src/Fighter.cpp)、[機体設定](simulator_dist/simulator/user_plugins/r8_contest_models/r8_contest_models/config/factory/asset.json))
2. **発射と目標更新**: 弾は発射信号を受けると機体から切り離され、発射時刻、目標、姿勢を設定します。飛翔中は弾体センサーが目標を捕捉できれば `SELF`、機体から新しい目標情報を受ければ `GUIDED`、どちらもなければ最後の目標情報を外挿する `MEMORY` になります。推定位置・速度は誘導とセンサーへの指令に使われます。推定目標までの距離が `Lref` 未満になると弾体センサーを有効化します。([Missile.cpp](simulator_dist/simulator/src/Missile.cpp))
3. **誘導と運動**: `PropNav` は相対位置 `rr` と相対速度 `vr` から視線角速度 `rr × vr / |rr|²` を求め、設定ゲイン `G` を掛けた加速度指令を作ります。オープン部門の `EkkerMissile` はこの指令を荷重制限に収め、推力、燃焼による質量変化、空力、重力を用いて位置と速度を更新します。ユース部門の `PlanarMissile` は運動を水平な 2 次元平面に拘束します。([Missile.cpp](simulator_dist/simulator/src/Missile.cpp)、[EkkerMissile.cpp](simulator_dist/simulator/src/EkkerMissile.cpp)、[PlanarMissile.cpp](simulator_dist/simulator/user_plugins/r8_contest_models/src/PlanarMissile.cpp))
4. **命中と終了**: 飛翔ステップごとに敵機の前後位置と弾の前後位置から相対移動区間の最接近距離を計算し、`hitD` 未満なら命中です。命中時は敵機と弾の破棄を要求し、`Hit` イベントを発生させます。命中しなくても最大飛翔時間の超過、地面への到達、または燃焼後の規定速度未満で弾は終了します。([Missile.cpp](simulator_dist/simulator/src/Missile.cpp)、[EkkerMissile.cpp](simulator_dist/simulator/src/EkkerMissile.cpp))

## 第5回モデルの主な設定

| 項目 | オープン部門の基本値 | 意味 |
| --- | ---: | --- |
| 弾数 `numMsls` | 6 | 戦闘機 1 機あたりの基本搭載数 |
| センサー距離 `Lref` | 10,000 | 弾体センサーの距離条件 |
| 最大飛翔時間 `tMax` | 150 | 発射後の時間上限 |
| 燃焼時間 `tBurn` | 5.34 | 推力が働く時間 |
| 命中距離 `hitD` | 1,000 | 最接近距離がこの値未満なら命中 |
| 最低速度 `minV` | 150 | 燃焼後、これ未満なら飛翔終了 |

値は[モデル設定](simulator_dist/simulator/user_plugins/r8_contest_models/r8_contest_models/config/factory/asset.json)によります。オープン部門の対戦設定では弾数や推力がランダム化される場合があります。([fight.py](simulator_dist/src/fight.py))

## 結果の読み方

対戦結果の `launchedMissiles` は初期弾数から残弾数を引いた発射数です。`hitCounts` は `Hit` イベントから集計した命中数で、対戦スコアでは命中数を発射数で割った値も使います。`evaluator.py` は各エピソードの勝者、終了理由、得点、命中数、発射数を出力します。([fight.py](simulator_dist/src/fight.py)、[evaluator.py](simulator_dist/simulator/sample/scripts/R8Contest/MinimumEvaluation/evaluator.py))

現在のクラウド環境での確認コマンド（CPU、表示なし）:

```bash
cd /workspace/ASRC_cloud/simulator_dist/simulator/sample/scripts/R8Contest/MinimumEvaluation
LD_LIBRARY_PATH=/workspace/.uv-python/cpython-3.10.22-linux-x86_64-gnu/lib \
  /workspace/.asrc-venv/bin/python evaluator.py Rule-Fixed Rule-Fixed -n 1 -l /workspace/asrc-eval-result
```

この条件で 1 エピソードを実行し、`ELIMINATION` で終了しました。出力は青側が 21 発、赤側が 19 発、青側の命中が 3 回、勝者が `Rule-Fixed_Alpha` でした。勝敗や発射数は対戦条件により変わります。
