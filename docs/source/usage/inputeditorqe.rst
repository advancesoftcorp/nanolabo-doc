.. _inputeditorqe:

.. |editormenuicon| image:: /img/editormenuicon.png
    :align: bottom

.. |add| image:: /img/add.png
    :align: bottom 

.. |remove| image:: /img/remove.png
    :align: bottom 

.. |import| image:: /img/import.png
    :align: bottom 

.. |view| image:: /img/view.png
    :align: bottom 

.. |to_be_smooth| image:: /img/to_be_smooth.png
    :align: bottom 

==========================================================
入力ファイルエディター（Quantum ESPRESSO固有の設定）
==========================================================

.. _pseudopotential:

擬ポテンシャルの設定
================================

画面右下のメニュー |editormenuicon| から :guilabel:`Geometry` を選び、 :guilabel:`Elements` の :guilabel:`Element's Properties` で擬ポテンシャルの設定を行います。各元素の :guilabel:`Pseudopotential` 欄にあるボタンをクリックすると、擬ポテンシャルファイルを選択できます。また、設定に応じたカットオフエネルギーの推奨値が下部に表示されます。

擬ポテンシャルファイルを追加する場合は、左上メニュー |mainmenuicon| から :menuselection:`Import --> Import Pseudopotential` でインポートします。

擬ポテンシャル変更後、 :guilabel:`SCF` の設定で :guilabel:`Cutoff` 入力欄のデフォルト値設定ボタン |default| をクリックすると、更新されたカットオフエネルギーの推奨値が入力されます。

.. |mainmenuicon| image:: /img/mainmenuicon.png
.. |default| image:: /img/default.png

.. _kpointpath:

バンド計算の経路
=================================

動画：:ref:`バンド構造の表示 <demo_band>`

画面右下のメニュー |editormenuicon| から :guilabel:`Band` または :guilabel:`Ph. Dispersion` を選ぶと、設定項目の中に :guilabel:`Path through B.Z.` （バンド計算の経路）があります。経路は、セル（ブラベー格子）に合わせて自動的に設定されます。ここでは、経路を変更する場合の設定方法を説明します。

:guilabel:`Symbol` では、経由する点を指定します。リストボックス中に無い任意の点を指定したい場合は、 :guilabel:`Symbol` を空白にし、座標を :guilabel:`kx, ky, kz` （または :guilabel:`qx, qy, qz` ）に入力します。

点の追加、削除、入れ替えは行の右クリックメニューから行います。追加の際は、クリックした行の次に新しい行が挿入されます。

:guilabel:`nk` （または :guilabel:`nq` ）には、その行と次の行で指定した点の間で計算する点の数を指定します。例えば画像の1行目では :guilabel:`nk` に20と入力していますが、これはその行で指定している\ |gamma|\ 点と、次の行で指定しているY点の間の20点で計算することを表します。

また :guilabel:`nk` に0を入力すると、その行と次の行で指定した点の間では計算を行いません。バンド図上では、その行と次の行の点が重なって表示されます。

.. image:: /img/kpointpath.png

.. |gamma| raw:: html

   &Gamma;

.. _esm:

ESM法の設定
=================================

動画：:ref:`ESM法 <demo_esm>`

画面右下のメニュー |editormenuicon| から :guilabel:`SCF` を選ぶと、設定項目の中にIsolated Systemがあります。Isolated Systemの中にあるIsolation MethodからEffective Screening Method（ESM法）を選びます。

ESM法を有効にすると、計算の都合上、原子構造がスラブ面の法線方向にシフトすることがあります。

計算後、結果表示の :guilabel:`ESM.pot` に、面方向に平均した静電ポテンシャルが表示されます。また、セルの両端（Left side・Right side）の静電ポテンシャルとフェルミエネルギーの差から求めた仕事関数（Work function）が表示されます。

.. image:: /img/esm1.png

.. _neb:

NEB法の設定
=================================

動画：:ref:`NEB法 <demo_neb>`、:ref:`demo_nebcalc`

画面右下のメニュー |editormenuicon| から :guilabel:`NEB` を選ぶと、設定項目の中にImagesがあります。ImagesではNEB法の計算に用いる初期イメージの編集を行います。この設定方法を説明します。

はじめは現在のプロジェクトの構造のみがイメージ（First）に追加されています。この状態で |add| をクリックするとプロジェクトの選択画面が出るので、他端のイメージ（Last）を指定します。このとき中間イメージ（Intermediate）が自動で生成されます。

.. image:: /img/neb1.png

個別のイメージに対する操作は各行のボタンから行います。

- イメージを追加するには |add| をクリックします。選択中のイメージの後に新規イメージが挿入されます。
- イメージを削除するには |remove| をクリックします。
- イメージを別の構造に置き換えるには、 |import| をクリックして、置き換えたい構造を含むプロジェクトを選びます。
- イメージの構造を確認するには、 |view| をクリックします。選択中のイメージ以外は残像で表示されます。

イメージ全体をスムーズ化するには、 |to_be_smooth| をクリックします。

.. image:: /img/neb2.png

.. hint::

 正しくNEB計算を行うには、各イメージの対応する原子が入力ファイル内で同じ順序に並んでいる必要があります。イメージの追加時には原子間の結合を元にして自動的に原子の並び替えを行います。このアルゴリズムは |settingicon| ボタンから調整できます。

 - Bond Watching: イメージ追加時に原子の並び替えを行うかどうかの設定です。 :guilabel:`no` に設定すると、元の入力ファイルの原子の順序がそのまま使われます。
 - Bond Scale: 原子間の距離から結合の有無を判定するときの係数です。

.. |settingicon| image:: /img/setting.png

.. _xafs:

XAFSの設定
=================================

画面右下のメニュー |editormenuicon| から :guilabel:`XAFS` を選ぶと、XAFSの設定画面が表示されます。ここではXAFS特有の設定について説明します。

:guilabel:`Super Cell` は、励起される原子どうしの距離を十分にとるための設定です。セルが小さい場合、周期境界条件により隣り合うセル中の励起原子からの影響を受けてしまいますが、自動的にスーパーセルを作ることでこれを防ぎます。スーパーセルの繰り返し回数はセルサイズに基づいて適切な値が自動的に入ります。

:guilabel:`Target Atom` で励起される原子を選択します。 :guilabel:`Select Atom` ボタンをクリックし、原子をダブルクリックして選択します。 :guilabel:`End Selecting Atom` をクリックすると、選択した原子がボタンに表示されます。

次に、 :guilabel:`Core-hole P.P.` のボタンをクリックし、励起される原子に対する擬ポテンシャルを選択します。ここでは励起された後の、内殻にホールがある擬ポテンシャル（コアホール擬ポテンシャル）を選択する必要があります。NanoLabo Toolにはコアホール擬ポテンシャルは同梱されていませんので、必要に応じ :guilabel:`Download` ボタンからダウンロードしてください。通常、ファイル名に「star + 軌道名」（例えばstar1s）のようにホールの位置（＝励起元の軌道）が入っています。

また、XAFSの計算には内殻の波動関数の情報を使うため、その情報を含むGIPAW擬ポテンシャルを設定する必要があります。 画面右下のメニュー |editormenuicon| から :menuselection:`Geometry --> Elements` を開き、励起される原子の元素にGIPAW擬ポテンシャルを設定してください。通常、ファイル名に「gipaw」が入っています。

.. _tddft:

TD-DFTの設定
=================================

動画：:ref:`TDDFT計算 <demo_tddft>`

画面右下のメニュー |editormenuicon| から :guilabel:`TD-DFT` を選ぶと、線形応答の時間依存密度汎関数法(TD-DFT)による光吸収スペクトル・電子エネルギー損失スペクトル(EELS)の計算の設定画面が表示されます。計算には、Quantum ESPRESSOの ``turbo_lanczos`` （EELSの場合は ``turbo_eels`` ）と ``turbo_spectrum`` を使用します。

計算を実行すると、まずSCF計算を行い、その結果を使ってTD-DFTの計算を行います。既に同じ条件でのSCF計算結果がある場合、SCF計算は省略されます。

- Controlling Calculation
   :guilabel:`Max Steps` （Lanczos法の繰り返し回数）、 :guilabel:`Max Time` （最大計算時間）、 :guilabel:`Restart Mode` （前回の計算からの再開）を設定します。

- Linear Response
   :guilabel:`Algorithm` で近似の方法（TDDFT、RPA_with_CLFE、IPA）を選択します。 :guilabel:`Perform EELS` をyesにすると、光吸収スペクトルの代わりにEELSを計算します。光吸収スペクトルの場合は :guilabel:`Susceptibility` で計算する電気感受率の成分（xx、yy、zz、またはすべて）を、EELSの場合は運動量移行 :guilabel:`qx` ・ :guilabel:`qy` ・ :guilabel:`qz` を指定します。

- Spectrum
   スペクトルを計算するエネルギーの範囲（ :guilabel:`Min Energy` ・ :guilabel:`Max Energy` ）、刻み幅（ :guilabel:`Energy Step` ）、ブロードニングの幅（ :guilabel:`Broadening Width` ）を設定します。

各設定項目の詳細については、メインメニューの :menuselection:`Links of Web --> Quantum ESPRESSO` から開ける各プログラムのマニュアルを参照してください。

計算結果は、結果画面の :guilabel:`TD-DFT.abs` （吸収スペクトル。エネルギー・波長それぞれの表示があります）・ :guilabel:`TD-DFT.chi` （電気感受率）、EELSの場合は :guilabel:`EELS.eps` （誘電関数）・ :guilabel:`EELS.chi` （電気感受率）で確認できます。

.. _cpmd:

CPMDの設定
=================================

画面右下のメニュー |editormenuicon| から :guilabel:`MD` を選び、 :guilabel:`CPMD` タブの :guilabel:`Car-Parrinello` をyesに設定することで、Car-Parrinello法を使った分子動力学計算を行います。

最初に電子状態のSCF計算を行い、そこから電子状態と原子構造を時間発展させます。最初のSCF計算の手法は :guilabel:`Initial SCF` で設定します。その他、電子状態計算のパラメーターは :guilabel:`SCF` 画面での設定内容を参照して決められますが、CPMDの制約に合わせて変更されることがあります。

また、擬ポテンシャルについて以下の制約があります。

- ウルトラソフト擬ポテンシャルを使う場合は、box gridを設定する必要があります。
- PAW擬ポテンシャルは使えません。

.. _gipaw:

NMRスペクトルの設定
=================================

画面右下のメニュー |editormenuicon| から :guilabel:`GIPAW` を選ぶと、NMRスペクトルの設定画面が表示されます。

:guilabel:`Macroscopic Shape` をyesにすると、試料のマクロな形状を考慮した補正を行います。 :guilabel:`Shape Tensor` で形状に応じた各軸方向の補正を指定します。

参照物質の遮蔽テンソル :math:`\sigma_\mathrm{ref}` は、結果プロット画面で設定できます。

.. _phdisp:

フォノン分散の設定
==================================

動画：:ref:`フォノン計算 <demo_phonon>`

画面右下のメニュー |editormenuicon| から :guilabel:`Ph. Dispersion` を選ぶと、フォノン分散の設定画面が表示されます。

:guilabel:`DOS` タブの :guilabel:`Calc. DOS` 、 :guilabel:`BAND` タブの :guilabel:`Calc. Band` をそれぞれyesに設定することで、フォノン状態密度、フォノンバンドの計算を行います。

:guilabel:`Non-Analytic Term` をyesに設定すると、LO-TO分裂を考慮した計算を行います。補正を有効にするために、あらかじめ :guilabel:`Phonon` で\ |gamma|\ 点 (qx, qy, qz) = (0, 0, 0) 、:guilabel:`Dielectric Constant` ・ :guilabel:`Effective Charge` をyesに設定して計算を行い、ボルン有効電荷を得ておく必要があります。ボルン有効電荷が計算されていない場合、 :guilabel:`Non-Analytic Term` がyesでも補正なしの計算になります。
