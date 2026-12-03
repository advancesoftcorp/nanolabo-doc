.. _flow:

==========
使用の流れ
==========

.. image:: /img/overview.svg

1. 解析したい物質を決めます。
    \ 

2. 原子構造情報ファイルを用意します。
    画面上部の検索ボックスから、外部の材料データベース（\ `Materials Project <https://materialsproject.org/>`_\ 、\ `PubChem <https://pubchem.ncbi.nlm.nih.gov/>`_\ ）を物質名や化学式で検索できます。また、お手持ちのファイルを読み込んだり、原子構造の編集（モデリング）ができます。

    (\ |rarr|\ :doc:`usage/initial` |rarr|\ :doc:`usage/explorer`)

3. 解析の方法（計算エンジン）を選び、設定を行います。
    計算条件などを指定する入力ファイルをGUI上で作成できます。

    (\ |rarr|\ :doc:`usage/project` |rarr|\ :doc:`usage/inputeditor`)

4. 計算を実行します。
    (\ |rarr|\ :doc:`usage/calculation`)

5. 結果を確認します。
    画像や動画として結果を可視化し、ご活用ください。

    (\ |rarr|\ :doc:`usage/result`)

.. |rarr| raw:: html

   &rarr;


.. _tutorial:

チュートリアル：シリコンのバンド構造
==========================================

上記の流れに沿って、Quantum ESPRESSOでシリコン結晶のバンド構造を計算する例を示します。各操作の詳細はリンク先のページを参照してください。同様の操作は動画（\ :ref:`demo_dftmd`\ ）でもご覧いただけます。

1. 原子構造を用意します。
    画面右上の検索ボックスに ``Si`` と入力し、Materials Projectを検索します。検索結果から、ダイヤモンド構造のシリコン（ ``mp-149`` ）を開くと、プロジェクト画面が表示されます。

    .. hint:: Materials Projectの検索にはAPIキーの設定が必要です（\ :ref:`materialsfinder`\ ）。APIキーを設定していない場合は、お手持ちのCIFファイルなどをエクスプローラーから開いても構いません。

2. 計算エンジンを確認します。
    シリコン（ ``mp-149`` ）のように原子数が少ない構造では、計算エンジンとしてQuantum ESPRESSOが自動的に選ばれています（\ :ref:`engine`\ ）。他の計算エンジンを使う場合は、左下のメニュー |projectmenuicon| から :guilabel:`Change calculator` で変更します。

3. 計算条件を設定します。
    右下のメニュー |editormenuicon| から :guilabel:`SCF` を選び、計算条件を確認します。続いて :guilabel:`Band` を選びます。バンド計算の経路（ :guilabel:`Path through B.Z.` ）はセルに合わせて自動的に設定されていますので、必要に応じて変更します（\ :ref:`kpointpath`\ ）。

4. プロジェクトを保存します。
    左下のメニュー |projectmenuicon| から :guilabel:`Save` をクリックし、保存場所とプロジェクト名を設定します（\ :ref:`save`\ ）。

5. 計算を実行します。
    左下のメニュー |projectmenuicon| から :guilabel:`Run` をクリックし、 :guilabel:`Job Type` で :guilabel:`Band` を選択します。 :guilabel:`Host Name` は :guilabel:`localhost` のまま、 :guilabel:`#Processes` ・ :guilabel:`#Threads` でお使いのマシンに合わせた並列数を設定し、 :guilabel:`OK` をクリックします（\ :doc:`usage/calculation`\ ）。

6. 結果を確認します。
    計算が終わったら、結果画面で :guilabel:`BAND` をクリックし、バンド構造を表示します（\ :doc:`usage/result`\ ）。

同じプロジェクトで :guilabel:`DOS` の計算を行えば状態密度を、 :guilabel:`Optimize` の計算を行えば構造最適化を行うことができます。各計算エンジンで行える計算の種類は\ :ref:`engine`\ を参照してください。

.. |projectmenuicon| image:: /img/projectmenuicon.png
.. |editormenuicon| image:: /img/editormenuicon.png
