.. _settings:

==============================
メインメニューの設定項目
==============================

画面左上のアイコン |mainmenuicon| から開くメインメニューのうち、各種設定を行う項目の一覧です。それぞれの設定の詳しい使い方は、リンク先のページを参照してください。

.. |mainmenuicon| image:: /img/mainmenuicon.png

.. _settings_properties:

Properties
==============================

NanoLabo本体や、外部のプログラム・計算エンジンに関する設定を行います。

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - 項目
     - 内容
   * - :guilabel:`Java VM`
     - NanoLabo本体(Java VM)が使用するメモリの最小・最大サイズと、Java VMの追加の引数を設定します。大きな系を扱う場合や、メモリ不足で動作が遅くなる場合に変更してください。
   * - :guilabel:`Python`
     - LAMMPSで汎用グラフニューラルネットワーク(GNN)力場を使うためのPython実行ファイルを、力場のパッケージごとに設定します（\ :doc:`gnnp`\ ）。
   * - :guilabel:`Julia`
     - ThreeBodyTBを実行するためのJulia実行ファイルと、実行時のオプションを設定します（\ :doc:`inputeditortb3`\ ）。
   * - :guilabel:`Jupyter Lab`
     - Jupyter Interface for NanoLaboで接続するJupyterLabの環境を設定します（\ :doc:`jupyter`\ ）。
   * - :guilabel:`Text editor`
     - 結果画面の :guilabel:`Text editor` 等で使用する外部のテキストエディターと、その引数を設定します。
   * - :guilabel:`Autopilot`
     - モデラーのAutopilot機能の動作、音声入力、利用規約等の設定を行います（\ :ref:`autopilot`\ ）。
   * - :guilabel:`Advance/PHASE`
     - （Windows・Linuxのみ）Advance/PHASEを使用するかどうかと、PHASE-Viewerのパスを設定します。
   * - :guilabel:`Advance/NeuralMD`
     - NeuralMDの実行ファイル・ライセンス・MPI・GPU数など、NeuralMD連携機能の実行に関する設定を行います（\ :doc:`grandproject`\ 、\ :doc:`slhmc`\ ）。
   * - :guilabel:`Quantum ESPRESSO`
     - ローカル実行時に使用するQuantum ESPRESSOの実行ファイル（ :file:`pw.x` 等）とMPIのパス・コマンドを設定します。パスがデフォルトで正しく設定されない場合や、別のビルドを使いたい場合に設定してください。
   * - :guilabel:`LAMMPS`
     - ローカル実行時に使用するLAMMPSの実行ファイルとMPIのパス・コマンドのほか、実行前の入力ファイル確認画面の表示や、結果のプロットに使うデータ点数を設定します（\ :doc:`calculation`\ 、\ :doc:`result`\ ）。

.. _settings_jobmanager:

Job manager
==============================

（Linuxのみ）ローカル実行時に使用するジョブ管理システムを設定します（\ :ref:`job`\ ）。

.. _settings_network:

Network
==============================

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - 項目
     - 内容
   * - :guilabel:`SSH server`
     - リモート実行に使用するサーバーとキューを設定します。 :guilabel:`Add FOCUS` で、FOCUSスパコン用の設定例を追加できます（\ :doc:`sshserver`\ ）。
   * - :guilabel:`Lambda server`
     - 外部プログラムを介してジョブを投入するための設定です（\ :ref:`lambdaserver`\ ）。
   * - :guilabel:`Proxy server`
     - インターネットへの接続にプロキシサーバーを使う場合に、ホスト名・ポート・PAC・認証情報を設定します。
   * - :guilabel:`cURL command`
     - 材料データベース検索やライセンス認証などの通信に使用するcURLのコマンドとオプションを設定します。

.. _settings_import:

Import
==============================

NanoLaboで使用するデータの追加・削除を行います。

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - 項目
     - 内容
   * - :guilabel:`Import Pseudopotential` / :guilabel:`Delete Pseudopotential`
     - Quantum ESPRESSOで使用する擬ポテンシャルファイルの追加・削除を行います（\ :ref:`pseudopotential`\ ）。
   * - :guilabel:`Import Adsorbate molecule` / :guilabel:`Delete Adsorbate molecule`
     - モデラーの分子吸着で使用する吸着分子の追加・削除を行います（\ :ref:`adsorption`\ ）。
   * - :guilabel:`Import GNNP model` / :guilabel:`Delete GNNP model`
     - LAMMPSで使用する汎用グラフニューラルネットワーク(GNN)力場のモデルファイルの追加・削除を、力場のパッケージ（MatGL、CHGNet、MACE、MACE-OFF、Orb、MatterSim、FAIR-Chem、SevenNet）ごとに行います（\ :ref:`gnnpimport`\ ）。
