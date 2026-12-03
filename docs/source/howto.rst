.. _howto:

==========================
目的別ガイド
==========================

「何をしたいか」から、使う機能とマニュアルの該当箇所を探すためのページです。各項目のリンク先で、詳しい操作方法を説明しています。計算エンジンの選び方は\ :ref:`engine`\ を、全体の操作の流れは\ :doc:`flow`\ を参照してください。

.. note:: :guilabel:`[Pro版]` と記載した機能は、Pro版でのみ使用できます（\ :ref:`edition`\ ）。

.. _howto_structure:

原子構造を用意する
==========================

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - やりたいこと
     - 方法
   * - 結晶構造をデータベースから探す
     - 画面右上の検索欄に物質名・化学式を入力し、Materials Projectを検索します（\ :ref:`materialsfinder`\ ）。APIキーの設定が必要です。
   * - 分子の構造をデータベースから探す
     - 同じ検索欄から、PubChemを検索できます（\ :ref:`materialsfinder`\ ）。（動画：\ :ref:`分子構造検索 <demo_search>`\ ）
   * - 手元の構造ファイル（CIF・POSCAR・XYZ等）を開く
     - NanoLaboの画面にファイルをドラッグ＆ドロップするか、エクスプローラーからファイルを開きます。対応形式は\ :ref:`filetype`\ を参照してください。
   * - ウェブサイトから構造ファイルをダウンロードして使う
     - 内蔵のウェブブラウザーでダウンロードしたファイルは、エクスプローラーの :guilabel:`Downloads` から開けます（\ :ref:`download`\ ）。
   * - 有機分子を描いて作る
     - 分子エディター（JSME）で作図します（\ :ref:`createmolecule`\ 、\ :ref:`drawing`\ ）。（動画：\ :ref:`有機分子の作成 <demo_drawing>`\ ）
   * - 言葉で指示してモデルを作る
     - Autopilot機能を使います（\ :ref:`autopilot`\ ）。

.. _howto_modeling:

モデルを作る・加工する
==========================

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - やりたいこと
     - 方法
   * - スーパーセルを作る
     - モデラーの :guilabel:`Cell` タブを使います（\ :ref:`supercell`\ 、\ :ref:`nondiagsupercell`\ ）。（動画：\ :ref:`スーパーセルモデルの作成 <demo_supercell>`\ ）
   * - 基本単位胞（Primitive Cell）・標準単位胞（Standard Cell）に変換する
     - モデラーの :guilabel:`Crystal` タブを使います（\ :ref:`conversion`\ ）。（動画：\ :ref:`セル変換 <demo_conversion>`\ ）
   * - 元素を置換する（不純物・ドープ）
     - :ref:`substitution`\ （動画：\ :ref:`元素置換 <demo_substitution>`\ ）
   * - 空孔（点欠陥）を作る
     - :ref:`defect`
   * - 表面（スラブ）モデルを作る
     - 結晶面をミラー指数で指定し、スラブと真空層の厚さを調整して作成します（\ :ref:`slab`\ ）。（動画：\ :ref:`スラブモデルの作成 <demo_slab>`\ ）
   * - 表面に分子を吸着させる
     - :ref:`adsorption`\ （動画：\ :ref:`表面への小分子吸着 <demo_adsorption>`\ ）
   * - 2つの結晶の界面モデルを作る
     - :guilabel:`[Pro版]` :ref:`interface`\ （動画：\ :ref:`界面モデルの作成 <demo_interface>`、:ref:`界面ビルダーの作成 <demo_interfacebuilder>`\ ）
   * - 液体・溶媒分子を詰めたモデルを作る
     - 分子充填を使います（\ :ref:`packing`\ ）。（動画：\ :ref:`溶媒分子充填 <demo_packing>`\ ）
   * - 高分子を詰めたモデルを作る
     - :guilabel:`[Pro版]` :ref:`polymer`\ （動画：\ :ref:`高分子モデラー <demo_polymer>`\ ）
   * - 格子ベクトル・原子位置を数値で調整する
     - :ref:`latticevector`\ 、\ :ref:`atompositions`\ 、\ :ref:`translation`
   * - 原子を追加・削除・移動する
     - ビューワー上で直接編集できます（\ :ref:`basic-mod`\ ）。
   * - 計算中に一部の原子を固定する
     - :ref:`mobile`

.. _howto_analysis_structure:

原子構造を調べる
==========================

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - やりたいこと
     - 方法
   * - 空間群を調べる
     - :ref:`spacegroup`
   * - 結合長・結合角・二面角を測る
     - :ref:`geoinfo`
   * - 原子構造をファイルに書き出す
     - :ref:`exportatomconfig`
   * - 構造最適化・MDの後の構造で次の計算を行う
     - 結果画面で原子構造を更新します（\ :ref:`updateatomconfig`\ ）。

.. _howto_electronic:

電子状態を計算する（Quantum ESPRESSO）
=======================================

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - やりたいこと
     - 方法
   * - 全エネルギーを求める
     - :guilabel:`SCF` で計算します（\ :ref:`engine`\ ）。結果の :guilabel:`SCF.ene` で収束の様子を確認できます（\ :ref:`resulttypes_qe`\ ）。（動画：\ :ref:`SCF計算 <demo_scf>`\ ）
   * - 構造を最適化する
     - :guilabel:`Optimize` で計算します（\ :ref:`engine`\ ）。 :guilabel:`Cell's Optimization` を設定すると、格子定数も最適化できます。（動画：\ :ref:`構造最適化計算 <demo_opt>`\ ）
   * - バンド構造を描く
     - :guilabel:`Band` で計算します。バンドの経路はセルに合わせて自動設定されます（\ :ref:`kpointpath`\ ）。手順は\ :ref:`tutorial`\ を参照してください。（動画：\ :ref:`バンド構造の表示 <demo_band>`\ ）
   * - バンドギャップを調べる
     - :guilabel:`BAND` ・ :guilabel:`DOS` のプロットに、バンドギャップの値が表示されます（\ :ref:`plot`\ ）。
   * - 状態密度（DOS）・部分状態密度（PDOS）を描く
     - :guilabel:`DOS` で計算します。PDOSは元素・軌道を選んで表示できます（\ :doc:`usage/resultpdos`\ ）。（動画：\ :ref:`状態密度の表示 <demo_dos>`\ ）
   * - 電荷密度・ポテンシャル・波動関数を3Dで見る
     - :guilabel:`SCF` の :guilabel:`Standard Setting` にある :guilabel:`3D Volumes` で出力する量を選び、結果の :guilabel:`3D` で表示します（\ :ref:`viewer3d`\ ）。差分の表示もできます。
   * - 吸着エネルギーを求める
     - 吸着構造・表面のみ・分子のみの各モデルで計算した全エネルギーの差から求めます。モデルの作り方は\ :ref:`slab`\ 、\ :ref:`adsorption`\ を参照してください。
   * - 仕事関数を求める
     - :guilabel:`SCF` でESM法を設定して計算すると、結果の :guilabel:`ESM.pot` に、セルの両端の仕事関数が表示されます（\ :ref:`esm`\ ）。
   * - ショットキー障壁を調べる
     - 金属と半導体の界面モデルで :guilabel:`DOS` を計算し、PDOS電卓で界面付近とバルク部分の層ごとのPDOSを描いて比べます（\ :doc:`usage/resultpdos`\ ）。
   * - 磁性体（スピン分極）を計算する
     - :guilabel:`SCF` の :guilabel:`Magnetization` で、スピン分極と各原子の初期磁化を設定します（\ :doc:`usage/inputeditorqe`\ ）。スピン軌道相互作用の設定もここにあります。
   * - DFT+U（GGA+U）を使う
     - :guilabel:`SCF` の :guilabel:`GGA+U` で、元素ごとのU値を設定します。
   * - ファンデルワールス補正・ハイブリッド汎関数を使う
     - :guilabel:`SCF` の :guilabel:`XC Functional` で設定します。
   * - 金属を計算する（スメアリング）
     - :guilabel:`SCF` の :guilabel:`Standard Setting` にある :guilabel:`Occupations` ・ :guilabel:`Smearing` で設定します。
   * - イオン・荷電状態を計算する
     - :guilabel:`SCF` の :guilabel:`Charge` で、系の全電荷を設定します。
   * - 表面・界面に電場をかける、電極界面を扱う
     - ESM法を使います（\ :ref:`esm`\ ）。（動画：\ :ref:`ESM法 <demo_esm>`\ ）
   * - 擬ポテンシャルを選ぶ・追加する
     - :ref:`pseudopotential`
   * - 計算が収束しない
     - :ref:`error`\ と\ :doc:`faq`\ を参照してください。

.. _howto_spectrum:

スペクトル・物性値を求める（Quantum ESPRESSO）
================================================

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - やりたいこと
     - 方法
   * - 光吸収スペクトル（UV-可視）・誘電関数を求める
     - :guilabel:`TD-DFT` で計算します（\ :ref:`tddft`\ ）。（動画：\ :ref:`TDDFT計算 <demo_tddft>`\ ）
   * - 電子エネルギー損失スペクトル（EELS）を求める
     - :guilabel:`TD-DFT` でEELSを選びます（\ :ref:`tddft`\ ）。
   * - X線吸収スペクトル（XAFS）を求める
     - :ref:`xafs`
   * - NMRスペクトルを求める
     - :guilabel:`[Pro版]` :ref:`gipaw`
   * - フォノン分散・フォノン状態密度を求める
     - :guilabel:`Ph. Dispersion` で設定します（\ :ref:`phdisp`\ ）。（動画：\ :ref:`フォノン計算 <demo_phonon>`\ ）
   * - 赤外（IR）スペクトル・振動モードを見る
     - :guilabel:`Phonon` の結果の :guilabel:`Phonon.IR` ・ :guilabel:`Phonon.mode` で確認します（\ :ref:`phononmode`\ ）。

.. _howto_reaction:

反応経路・拡散の障壁を求める
==============================

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - やりたいこと
     - 方法
   * - 反応・拡散の経路とエネルギー障壁を求める
     - NEB法を使います（\ :ref:`neb`\ ）。結果の :guilabel:`NEB.ene` でエネルギー障壁を、 :guilabel:`NEB.movie` で経路を確認できます。（動画：\ :ref:`NEB法 <demo_neb>`、:ref:`demo_nebcalc`\ ）

.. _howto_md:

分子動力学計算を行う
==========================

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - やりたいこと
     - 方法
   * - 第一原理分子動力学計算を行う
     - Quantum ESPRESSOの :guilabel:`MD` で計算します。Car-Parrinello法も使えます（\ :ref:`cpmd`\ ）。（動画：\ :ref:`Quantum ESPRESSOで分子動力学計算 <demo_qemd>`\ ）
   * - 古典分子動力学計算を行う
     - LAMMPSを使い、力場（\ :ref:`forcefield`\ ）と計算過程（\ :ref:`scheme`\ ）を設定します。 :guilabel:`Scheme` の :guilabel:`Type of Calculation` は :guilabel:`Molecular Dynamics` にします。（動画：\ :ref:`LAMMPSで分子動力学計算 <demo_lammpsmd>`、:ref:`demo_dftmd`\ ）
   * - 力場を使って構造を最適化する
     - LAMMPSの :guilabel:`Scheme` で、 :guilabel:`Type of Calculation` を :guilabel:`Optimization` （原子座標のみ）または :guilabel:`Optimization with Cell` （セルと原子座標）に設定します（\ :ref:`scheme`\ ）。
   * - 有機分子・高分子の力場を割り当てる
     - LAMMPSの :guilabel:`Force-Field` で、OPLS-AAパラメーターセットに基づく電荷・Lennard-Jonesパラメーターを自動で割り当てられます（\ :ref:`forcefield`\ ）。
   * - 第一原理計算に近い精度で大規模な系を計算する
     - 汎用グラフニューラルネットワーク力場（\ :doc:`usage/gnnp`\ ）、またはAdvance/NeuralMDの力場（\ :ref:`forcefield_neuralmd`\ ）を使います。
   * - 温度・圧力を制御する（NVT・NPT等）
     - LAMMPSの :guilabel:`Scheme` で設定します（\ :ref:`scheme`\ ）。
   * - 電場・外力をかける、セルを変形させる
     - LAMMPSの :guilabel:`Option` で設定します（\ :ref:`option`\ ）。（動画：\ :ref:`demo_young`\ ）
   * - 拡散係数・平均二乗変位（MSD）を求める
     - LAMMPSの :guilabel:`Scheme` の :guilabel:`Statistical Properties` で設定します（\ :ref:`scheme`\ 、\ :ref:`resulttypes_lammps`\ ）。
   * - 動径分布関数（RDF）を求める
     - 同上
   * - 粘性係数・熱伝導率を求める
     - 同上
   * - 密度・体積・エネルギーの時間変化を見る
     - 結果のグラフで確認できます（\ :ref:`resulttypes_lammps`\ ）。データはCSVファイルにも保存できます。
   * - 任意の量を出力・グラフ化する
     - LAMMPSの :guilabel:`User's` で設定します（\ :ref:`users`\ ）。
   * - 原子の動きを動画で見る・保存する
     - :ref:`movie`

.. _howto_mlff:

機械学習力場を使う・作る
==========================

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - やりたいこと
     - 方法
   * - 学習済みの汎用力場（MACE・SevenNet・ORB等）を使う
     - :doc:`usage/gnnp`
   * - 教師データを作り、Advance/NeuralMDで力場を学習する
     - :doc:`usage/grandproject`
   * - 1つの初期構造から力場を自動生成する
     - :doc:`usage/slhmc`
   * - 学習済みのAdvance/NeuralMD力場を入手する
     - `力場データベース <https://www.nanolabo.advancesoft.jp/forcefield/>`_\ から、学習済みの力場ファイルをダウンロードできます。
   * - Advance/NeuralMDの力場で分子動力学計算を行う
     - LAMMPSの :guilabel:`Force-Field` でNeuralMDを選び、 :guilabel:`Potential File` に力場ファイルを設定します（\ :ref:`forcefield_neuralmd`\ ）。
   * - 学習した力場を使い、メトロポリス法（モンテカルロ法）で安定な原子配置を探索する
     - 元素の入れ替えや原子の変位を繰り返し、エネルギーの低い原子配置を探索します（\ :doc:`usage/metro`\ ）。合金・固溶体の元素配置や空孔の位置の探索に使えます。

.. _howto_run:

計算を実行・管理する
==========================

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - やりたいこと
     - 方法
   * - 自分のパソコンで計算を実行する
     - :doc:`usage/calculation`\ （動画：\ :ref:`ローカルマシンでの計算 <demo_local>`\ ）
   * - ローカルのジョブ管理システムで計算を実行する
     - ローカルジョブマネージャーで、PBS・SLURM・PJMを設定します（\ :ref:`localjobmanager`\ ）。
   * - 計算サーバー・スパコンで計算を実行する
     - SSHサーバーを設定します（\ :doc:`usage/sshserver`\ ）。（動画：\ :ref:`計算サーバーでの計算 <demo_server>`\ ）
   * - SSHで接続できない計算機で計算を実行する
     - :ref:`lambdaserver`
   * - Advance/NeuralMDの力場の学習・分子動力学計算でGPUを使う
     - （Linuxのみ） :menuselection:`Properties --> Advance/NeuralMD` でGPUの数を設定します（\ :ref:`localgpu`\ ）。
   * - 汎用グラフニューラルネットワーク力場でGPUを使う
     - GPU版のPyTorchをインストールします（\ :doc:`usage/gnnp`\ ）。
   * - 実行中の計算を確認・中止する
     - :ref:`job`
   * - 入力ファイルを直接確認・編集する
     - :ref:`texteditor`
   * - エラーの原因を調べる
     - ログファイル・エラー出力を確認します（\ :ref:`text`\ 、\ :ref:`error`\ ）。リモート実行の場合は\ :doc:`usage/jobtrouble`\ も参照してください。
   * - グラフ・画像を保存する
     - モデラーや結果画面の :guilabel:`Screen-shot` で画像ファイルに保存したり、クリップボードにコピーしたりできます（\ :ref:`plot`\ ）。

.. _howto_automation:

自動化・他ツールと連携する
==========================

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - やりたいこと
     - 方法
   * - Pythonのスクリプトで多数の計算を自動実行する
     - :doc:`python`
   * - JupyterLab・Matlantisと構造をやり取りする
     - :doc:`usage/jupyter`
   * - Advance/PHASEで計算する
     - 計算エンジンにAdvance/PHASEを選びます（\ :ref:`engine`\ ）。
   * - タイトバインディング法で電子状態を手早く計算する（ThreeBodyTB）
     - 計算エンジンにThreeBodyTBを選びます。事前にJulia環境の設定が必要です（\ :doc:`usage/inputeditortb3`\ ）。
   * - 操作方法をチャットで質問する
     - :ref:`chatbot_initial`
