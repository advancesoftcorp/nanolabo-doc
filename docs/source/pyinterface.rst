.. _pyinterface:

==========================
Pythonとの連携
==========================

NanoLaboには、Pythonに関連する機能として目的の異なる2つの機能があります。やりたいことに応じて、該当するページを参照してください。

.. list-table::
   :header-rows: 1
   :widths: 20 40 40

   * -
     - :doc:`Jupyter Interface for NanoLabo <usage/jupyter>`
     - :doc:`Python API <python>`
   * - 概要
     - NanoLabo内でJupyterLabを開き、NanoLaboとJupyterLab（ASE）の間で原子構造をやり取りします。
     - Pythonのスクリプトから、起動中のNanoLabo自体を操作します。
   * - 主な用途
     - NanoLaboで作成したモデルをPythonで解析・シミュレーションする、Pythonで作成した構造をNanoLaboで可視化する、Matlantis\ |tm|\ と連携する。
     - プロジェクトの作成・保存・計算実行や、原子構造・計算条件の変更を自動化する。
   * - Pythonの実行場所
     - JupyterLab（Matlantis\ |tm|\ またはオンプレミスのJupyterLab）
     - 任意のPython実行環境（NanoLaboに同梱のモジュール :file:`nanolabo.py` をインポート）。操作するNanoLaboをあらかじめ起動しておく必要があります。
   * - ライセンス
     - NanoLabo本体とは別にオプションのライセンスが必要です。
     - NanoLabo本体の機能として使用できます。

.. note::

   LAMMPSで汎用グラフニューラルネットワーク(GNN)力場を使うために :menuselection:`Properties --> Python` で設定するPython環境は、上記の2つの機能とは関係ありません。GNN力場の設定については\ :doc:`usage/gnnp`\ を参照してください。

.. toctree::
   :maxdepth: 2

   usage/jupyter
   python

.. |tm| raw:: html

   &trade;
