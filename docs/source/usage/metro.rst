.. _metro:

==============================================
メトロポリス法による構造生成
==============================================

学習を行ったニューラルネットワーク力場を使って、メトロポリス法（モンテカルロ法）による構造生成を行います。計算エンジンとしては、Advance/NeuralMDのメトロポリス法の機能を使用します。

.. note:: メトロポリス法による構造生成には、NeuralMDのライセンスは必要ありません。ただし、事前に学習済みのニューラルネットワークのデータ（ :file:`sannp.data` 等）が必要です。

本機能は、以下の2通りの方法で使用できます。

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - 使い方
     - 開き方
   * - グランドプロジェクトでの教師データの拡充
     - グランドプロジェクトの :guilabel:`Generating Geometries` で :guilabel:`Monte-Carlo (Metropolis)` を選び、 :guilabel:`Calculate MC` のボタンをクリックします（\ :ref:`grand_neumd`\ ）。
   * - 単独のプロジェクトでの構造探索
     - プロジェクトの左下のメニュー |projectmenuicon| から :guilabel:`Change calculator` をクリックし、 :guilabel:`Metropolis w/ NNP` を選択します。また、NeuralMDの設定ファイル :file:`sannp.metro` をエクスプローラーで開くこともできます。

.. |projectmenuicon| image:: /img/projectmenuicon.png

.. _metro_grand:

グランドプロジェクトでの使用
================================

元構造から、学習を行ったニューラルネットワークを使って、メトロポリス法による構造生成を行います。この構造を元に教師データを作り、ニューラルネットワークを再度学習させる（強化学習）ことで、より広いエネルギーの構造をカバーするニューラルネットワーク力場を作ることができます。

.. hint:: 元構造だけの状態ではメトロポリス法は使用できないので、最初はランダム構造を生成して教師データを作成し、初期力場を作成してください。

.. _metro_single:

単独のプロジェクトでの使用
================================

学習済みのニューラルネットワーク力場を使い、元素の入れ替えや原子の変位を繰り返して、エネルギーの低い原子配置を探索します。例えば、合金や固溶体における元素の配置や、空孔の位置の探索に利用できます。

.. _metrosetting:

設定画面
==============

既にニューラルネットワークの学習を行ったグランドプロジェクトからこの画面を開いた場合、ニューラルネットワークのデータが設定された状態になっています。

:guilabel:`Import Data of Neural Network Potential` ボタンが赤くなっている場合、ニューラルネットワークのデータが設定されていませんので、ボタンをクリックしてデータ（ :file:`sannp.data` 等）が含まれるフォルダを選択してください。

画面右側のパネルで、メトロポリス法の設定を行います。設定項目の詳細については、NeuralMDのドキュメントにある設定ファイルの説明 `sannp.metro <https://neuralmd-doc.readthedocs.io/ja/latest/usage/metro.html>`_ を参照してください。

右下のメニュー |editormenuicon| から、以下のエディターのモードを選びます。

.. |editormenuicon| image:: /img/editormenuicon.png

.. list-table::
   :widths: 25 75

   * - :guilabel:`Atoms`
     - 原子の配置の設定です。
   * - :guilabel:`Cell & Elements`
     - 格子ベクトルと、入れ替えを行う元素の組み合わせ（ :guilabel:`Swapping Elements` ）の設定です。
   * - :guilabel:`Metropolis`
     - ステップ数・温度・生成する構造の数・原子の変位量など、メトロポリス法の計算条件の設定です。

原子の入れ替えのための空孔を設定したい場合は、 :guilabel:`Atoms` でElementをXに変更してください。

設定後、左下メニューの :guilabel:`Run` から計算を実行してください。

.. image:: /img/metro_setting.png

.. _metroresult:

結果画面
==============

実行後、タブに戻るとResult画面が表示されます。

:guilabel:`Movie` でメトロポリス法の過程を動画として確認できます。

:guilabel:`Energy` ではステップごとの相対エネルギーの推移を、 :guilabel:`Adopted` ではステップごとの採用された構造の数をグラフで確認できます。また、 :guilabel:`IN` ・ :guilabel:`LOG` ・ :guilabel:`ERR` で入力ファイル・出力ファイル・エラー出力の内容を確認できます。

.. image:: /img/metroresult.png
