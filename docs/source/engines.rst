.. _engines:

==========================
計算エンジン別の設定
==========================

計算エンジンごとに固有の設定や、事前の準備が必要な機能について説明します。計算エンジンの選び方と、それぞれのエディターのモードの一覧は\ :ref:`計算エンジンの選択 <project>`\ を、すべての計算エンジンに共通する入力ファイルエディターの操作は\ :doc:`usage/inputeditor`\ を参照してください。

.. _engines_qe:

Quantum ESPRESSO
==========================

平面波基底・擬ポテンシャル法による第一原理計算（密度汎関数法）を行います。

.. toctree::
   :maxdepth: 2

   usage/inputeditorqe
   usage/resultpdos

.. _engines_lammps:

LAMMPS
==========================

力場を使った古典分子動力学計算を行います。汎用グラフニューラルネットワーク(GNN)力場を使う場合は、事前にPython環境の準備が必要です。

.. toctree::
   :maxdepth: 2

   usage/inputeditorlammps
   usage/gnnp

.. _engines_tb3:

ThreeBodyTB
==========================

三体間相互作用を考慮したタイトバインディング法による計算を行います。事前にJulia環境の準備が必要です。

.. toctree::
   :maxdepth: 2

   usage/inputeditortb3

.. _engines_neuralmd:

Advance/NeuralMD連携
==========================

ニューラルネットワーク力場の作成（教師データの作成・学習）と、それを使った構造生成を行います。ニューラルネットワークの学習を行う場合は、別途Advance/NeuralMDのライセンスが必要です。

.. toctree::
   :maxdepth: 2

   usage/grandproject
   usage/metro
   usage/slhmc
