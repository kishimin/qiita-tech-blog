---
title: 脆弱性の評価指標「CVSS」と「EPSS」について調べてみた
tags:
  - Security
  - 脆弱性
private: false
updated_at: '2026-11-30T06:45:23+09:00'
id: a0e26bc9bc7e0cd63b35
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

# はじめに

最近、PHP2shellやJava4Shellといった脆弱性の情報を見て、CVSSという言葉を目にしました。

PHP2shell

> It addresses two critical vulnerabilities, both rated CVSS v4.0 9.2.

https://www.php.net/archive/2026.php#2026-10-20-1

Java4Shell

![Oracleが公表しているJava4ShellのCVSS画像.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/2284906/bc557419-923d-4a64-bcd0-fd4237409f4e.png)

https://www.oracle.com/security-alerts/cspunov2026.html#AppendixJAVA

> Today, we are disclosing Java4Shell (CVE-2026-114938), a memory-corruption vulnerability in OpenJDK's Base64 decoder. OpenJDK is the most popular Java runtime. Under CVSS 4.0, this vulnerability scores 9.2 out of 10 (CRITICAL).

https://calif.io/java4shell

そういえば、以前受験した令和7年度春期の情報処理安全確保支援士試験でも、CVSSに関する問題が出題されていたことを思い出しました。

https://www.ipa.go.jp/shiken/mondai-kaiotu/nl10bi0000009lh8-att/2025r07h_sc_pm_qs.pdf

試験のときはCVSSについて深く理解できておらず、問題を解けた自信がありませんでした。

そこで、この機会にCVSSについて調べてみることにしました。

また、試験問題を見返してみると、EPSSというものも記載されていました。

EPSSについて記載されていたことを忘れていたので、併せて調べてみようと思います。

# CVSSとは？

OracleがCVSS v3.1、The PHP GroupとCalifがCVSS v4.0のスコアを公表しています。

まずは、CVSS v3.1についてです。

## CVSS v3.1

IPAがCVSS v3.1に関する資料を公開しています。

> 共通脆弱性評価システム CVSS（Common Vulnerability Scoring System）は、システムやソフトウェアが持つ脆弱性の深刻度を評価する国際的な指標である。情報システムの脆弱性に対するオープンで汎用的な評価手法であり、ベンダに依存しない共通の評価方法を定量的に示すことが可能である。

CVSSの3つの評価基準について、次のように説明されています。

> 基本評価基準 (Base Metrics)
> 脆弱性そのものの特性を評価する基準である。情報システムに求められる 3 つのセキュリティ特性、「機密性(Confidentiality Impact)」、「完全性(Integrity Impact)」、「可用性(Availability Impact)」に対する影響を、ネットワークから攻撃可能かどうかといった、攻撃条件の複雑さはどの程度かといった多様な基準で評価し、CVSS 基本値(Base Score)を算出する。この基準によって算出されたスコアは固定であり、時間の経過や利用環境によって変動しない。ベンダや脆弱性を公表する組織等が、脆弱性の固有の深刻度を表すために評価する基準である。

> 現状評価基準 (Temporal Metrics)
> 脆弱性の現在の深刻度を評価する基準である。Exploit コード/PoC コードの出現有無や対策情報が利用可能であるかといった基準で評価し、CVSS 現状値(Temporal Score)を算出する。この基準による評価結果は、脆弱性への対応状況に応じ、時間が経過すると変化する。ベンダや脆弱性を公表する組織等が、脆弱性の現状を表すために評価する基準である。

> 環境評価基準 (Environmental Metrics)
> ユーザの利用環境も含め、最終的な脆弱性の深刻度を評価する基準である。脆弱性の対処状況を評価し、CVSS 環境値(Environmental Score)を算出する。この基準による評価結果は、脆弱性に対して想定される脅威に応じ、ユーザ毎に変化する。ユーザが脆弱性への対応を決めるために評価する基準である。

特徴として、以下のようなものがあるようです。

> CVSS 基本値は、リスクではなく脆弱性そのものの深刻度を算出している。公的機関やベンダで算出される値となるため、企業内でのリスク評価の 1 つとして広く利用されている。そのため、活用法のノウハウが多く存在する利用しやすい評価値となっている。ただし、スコアリングの性質上±0.5 ポイントの誤差が許容されるため、スコアから判定される重大性（Critical/High/Medium/Low）の分類がブレる可能性が存在する。また、脆弱性そのものの深刻度を測定するという特性上、実環境での影響や実際に攻撃を受ける可能性となる脅威に関する評価がなされていない。

> CVSS 現状値は、リアルタイムの脅威情報に基づいて、実際に攻撃を受ける可能性の脅威度を算出する。公的機関やベンダで値が算出される場合もあるが、実際にはその評価が提供される場合は少ない。そのため、評価者側で脅威情報を確認し、スコアを算出する必要がある。

> CVSS 環境値は、実環境に沿ってスコアを評価者側で算出するため、実際のシステムに対して適切にリスク評価が可能である。一方で、実環境を正確に評価するには、評価者側で十分に資産・構成情報を平常時から管理しておく必要がある。これに加えて、評価するための項目の選定時に専門的な知識を有するため、CVSS 環境値の利用は形骸化している。

https://www.ipa.go.jp/jinzai/ics/core_human_resource/final_project/2024/f55m8k0000003v30-att/f55m8k0000003v94.pdf

### CVSS v3.1についてのまとめ

CVSSとは、脆弱性の深刻度を評価する国際的な指標です。

CVSS v3.1には、基本評価基準、現状評価基準、環境評価基準の3つの基準があります。

基本評価基準は、一般的に脆弱性を公開する機関が評価し、セキュリティのCIA（機密性、完全性、可用性）に則って、脆弱性そのものの深刻度を評価する基準です。

基本評価基準により、CVSS基本値が算出されます。

一般的にベンダーや脆弱性を公開する機関が出している情報です。

スコアには±0.5ポイントの誤差が許容されます。

OracleもJava4Shellに関して公表しています。

現状評価基準は、脆弱性を公開する機関や対応する企業が評価し、時間とともに変化する現在の脆弱性の深刻度を評価する基準です。

現状評価基準により、CVSS現状値が算出されます。

ベンダーや脆弱性を公開する機関からは、あまり提供されていません。

環境評価基準は、対応する企業が評価し、ユーザーごとに変化する、利用環境を含めた脆弱性の深刻度を評価する基準です。

環境評価基準により、CVSS環境値が算出されます。

## CVSS v4.0

次に、CVSS v4.0についてです。

IPAがCVSS v4.0に関する資料を公開しています。

> CVSS v3.1 の次のバージョンとして、CVSS v4.0 が FIRST より 2023 年 10 月に公開された。

以下が、CVSS v3.1から大きく異なる5つの観点です。

> ① 評価基準に“攻撃の難易度”と“攻撃による影響”を加味
> ② 脆弱性悪用時の影響の広がり具合を表す「スコープ」項目を除去
> ③ 「現状評価基準」を「脅威評価基準」へ名称変更し、3 つあった項目を「攻撃の成熟度」のみに改編
> ④ 脆弱性対応を行う上で有用となる情報を提供する「補助評価基準」の新設
> ⑤ CVSS v3.1 までは計算式から算出していたが、CVSS v4.0 では 270 個のスコア区分に振り分けた後、微調整をして算出（スコア算出方法の変更）

基本評価基準、脅威評価基準について説明がありました。

> 基本評価基準 (Base Metrics)
> 脆弱性そのものの特性を評価する基準である。情報システムに求められる 3 つのセキュリティ特性「機密性(Confidentiality Impact)」、「完全性(Integrity Impact)」、「可用性(Availability Impact)」に対する影響を、脆弱なシステムとそのシステムに関連する他のシステムに対して複数の項目で評価し、CVSS 基本値(Base Score)を算出する。この基準によって算出されたスコアは固定であり、時間の経過や利用環境によって変動しない。ベンダや脆弱性を公表する組織等が、脆弱性の固有の深刻度を表すために評価する基準であるといえる。

> 脅威評価基準 (Threat Metrics)
> 脆弱性の現在の深刻度を評価する基準である。Exploit コード/PoC コードの出現有無や悪用状況などから評価し、CVSS 脅威値(Threat Score)を算出する。脅威値は、脆弱性への対応状況に応じ、時間経過によって変化する。ベンダや脆弱性を公表する組織等で評価されることもあるが、一般的には評価者側で評価する基準である。

https://www.ipa.go.jp/jinzai/ics/core_human_resource/final_project/2024/f55m8k0000003v30-att/f55m8k0000003v94.pdf

### CVSS v4.0についてのまとめ

CVSS v3.1と異なるところを中心にまとめます。

CVSS v4.0には、基本評価基準、脅威評価基準、環境評価基準、補足評価基準の4つの基準があります。

基本評価基準は、一般的に脆弱性を公開する機関が評価し、セキュリティのCIA（機密性、完全性、可用性）に則って、脆弱性そのものの深刻度を評価する基準です。

基本評価基準により、CVSS基本値が算出されます。

一般的にベンダーや脆弱性を公開する機関が出している情報です。

スコアは固定です。

The PHP GroupがPHP2Shell、CalifがJava4Shellに関して公表しています。

脅威評価基準は、脆弱性を公開する機関や対応する企業が評価し、時間とともに変化する現在の脆弱性の深刻度を評価する基準です。

脅威評価基準により、CVSS脅威値が算出されます。

ベンダーや脆弱性を公開する機関からは、あまり提供されていません。

補足評価基準は、脆弱性に対応するうえで有用な情報を提供する基準です。

CVSS v3.1と異なり、計算式ではなく、スコア区分に振り分けた後、調整を行って算出します。

# EPSSとは？

IPAの資料に記載されていました。

> EPSS（Exploit Prediction Scoring System）は、脆弱性対応の優先度を判断するための指標として FIRST によって開発されている仕組みで、今後 30 日以内に脆弱性が悪用される蓋然性を一定の計算式によって算出するものである 。EPSS は、悪用された事実とその可能性を考慮する必要があるという思想のもと、脅威動向を取り入れた評価指標となっている。

https://www.ipa.go.jp/jinzai/ics/core_human_resource/final_project/2024/f55m8k0000003v30-att/f55m8k0000003v94.pdf

スコアの提供方法は以下のとおりです。

> EPSSは日々収集したインプットによってスコアリングされているため、時間が経過するとスコアも変動します。大規模なインプットおよび複雑な計算式よりスコアが算出されていることからEPSSのスコアをローカルで計算するためのツールなどは公開されておらず、現在はFIRSTにより日次で更新・提供が行われています。

> EPSSのスコアはFIRSTのWebページまたはAPIを通じて入手することができます。

https://www.pwc.com/jp/ja/knowledge/column/awareness-cyber-security/epss.html

### EPSSについてのまとめ

EPSSは、30日以内に脆弱性が悪用される可能性を計算した、脆弱性対応の優先度を評価するための指標です。

時間とともに変化し、FIRSTのWebページやAPIを通じて入手できます。

# CVSSとEPSSの違い

令和7年度春期情報処理安全確保支援士試験午後問題の問2では、手間の観点から違いが述べられています。

以下は、令和7年度春期情報処理安全確保支援士試験午後問題の問2の文章からの抜粋です。

![令和7年度春期情報処理安全確保支援士試験午後問題の問2の文章から抜粋画像.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/2284906/9d8dedfa-cd7e-429c-83da-3bbeeb0c61e2.png)

![令和7年度春期情報処理安全確保支援士試験午後問題の問2の文章内の⑤の問題画像.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/2284906/21e8ef9e-beb9-4c02-b321-4a67e4027b2b.png)

https://www.ipa.go.jp/shiken/mondai-kaiotu/nl10bi0000009lh8-att/2025r07h_sc_pm_qs.pdf

IPAが公表している解答例です。

![令和7年度春期情報処理安全確保支援士試験午後問題の問2の文章内の⑤の問題の回答例画像.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/2284906/6d4a9f26-d344-47da-ac13-0e53f07120e9.png)

https://www.ipa.go.jp/shiken/mondai-kaiotu/nl10bi0000009lh8-att/2025r07h_sc_pm_ans.pdf

CVSSの現状値は、公開サイトにある情報から判断する必要があり、手間がかかります。

一方、EPSSはFIRSTが公開している値をそのまま使えばよいので、手間がかからないという違いがあるようです。

# まとめ

CVSSとは、脆弱性の深刻度を評価する国際的な指標です。

CVSS v3.1には、基本評価基準、現状評価基準、環境評価基準の3つの基準があります。

基本評価基準は、脆弱性を公開する機関が評価し、機密性、完全性、可用性に則って、脆弱性そのものの深刻度を評価する基準です。

CVSS基本値を算出し、一般的に公表されている値です。

OracleもJava4ShellのCVSSを公表しています。

現状評価基準は、脆弱性を公開する機関や対応する企業が評価し、現在の脆弱性の深刻度を評価する基準です。

CVSS現状値を算出しますが、あまり公表されていません。

環境評価基準は、対応する企業が評価し、ユーザーごとの脆弱性の深刻度を評価する基準です。

CVSS環境値を算出します。

CVSS v4.0には、基本評価基準、脅威評価基準、環境評価基準、補足評価基準の4つの基準があります。

基本評価基準は、脆弱性を公開する機関が評価し、機密性、完全性、可用性に則って、脆弱性そのものの深刻度を評価する基準です。

スコアの算出方法などがCVSS v3.0と異なります。

CVSS基本値を算出し、一般的に公表されている値です。

The PHP GroupがPHP2Shell、CalifがJava4ShellのCVSSを公表しています。

脅威評価基準は、脆弱性を公開する機関や対応する企業が評価し、現在の脆弱性の深刻度を評価する基準です。

CVSS脅威値を算出しますが、あまり公表されていません。

環境評価基準はCVSS v3.1と変わりません。

補足評価基準は、脆弱性対応に関する有益な情報を提供する基準です。

CVSS v3.1とCVSS v4.0では、スコアの算出方法などに違いがあります。

EPSSとは、脆弱性対応の優先度を評価するための指標です。

CVSSとEPSSには、情報を集めるのに手間がかかるかどうかという違いがあります。CVSS現状値を算出するには、手間がかかります。

# 補足

## FIRST

FIRSTについて、以下のように説明されています。

> FIRST is the Forum of Incident Response and Security Teams. The idea of FIRST goes back until 1989, only one year after the CERT(r) Coordination Center was created after the infamous Internet worm. Back then incidents already were impacting not only one closed user group or organization, but any number of networks interconnected by the Internet.

https://www.first.org/about/

FIRSTは、脆弱性対応を行っている国際的な組織です。
