.. Advance/NanoLabo documentation master file, created by
   sphinx-quickstart on Tue May 29 15:03:58 2018.
   You can adapt this file completely to your liking, but it should at least
   contain the root `toctree` directive.

============================================
ナノ材料解析統合GUI Advance/NanoLabo
============================================

`Advance/PHASE <https://www.advancesoft.jp/products/nano/advance-phase/>`_\ （当社製品）および、\ `Quantum ESPRESSO <https://www.quantum-espresso.org/>`_\ や\ `LAMMPS <https://www.lammps.org/>`_\ などオープンソースのナノ材料解析ソフトウェアに対応した統合GUIです。\ `Materials Project <https://materialsproject.org/>`_\ などの材料データベースを検索し、モデリング・計算条件設定が極めて容易に行えます。計算実行後は、結果を瞬時にグラフィック表示できます。

本サイトはオンラインマニュアルです。製品ホームページは |nanolabologo|_ へどうぞ。

.. |nanolabologo| image:: /img/nanolabo.png
    :height: 2em
.. _nanolabologo: https://www.nanolabo.advancesoft.jp/

.. |nanolabologoen| image:: /img/nanolabo.png
    :height: 2em
.. _nanolabologoen: https://www.nanolabo.advancesoft.jp/en/

初めて使用される場合は、\ :doc:`インストール<install>`\ を行った後、\ :doc:`使用の流れ<flow>`\ をご確認ください。

やりたいことから機能を探す場合は、\ :doc:`目的別ガイド<howto>`\ をご覧ください。

|strong_link|_\ はこちら。

.. role:: strong
   :class: strong

.. |strong_link| replace:: :strong:`よくある質問(FAQ)`
.. _strong_link: faq.html

.. |strong_link_en| replace:: :strong:`Frequently Asked Questions`
.. _strong_link_en: faq.html

.. toctree::
   :maxdepth: 2
   :caption: はじめに

   install
   flow
   howto
   demo

.. toctree::
   :maxdepth: 2
   :caption: 機能の説明

   usage
   engines
   pyinterface

.. toctree::
   :maxdepth: 2
   :caption: サポート

   faq
   version
   link

.. Indices and tables
   ==================
   * :ref:`genindex`
   * :ref:`modindex`
   * :ref:`search`
