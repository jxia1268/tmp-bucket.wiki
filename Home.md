***
### [開発] Liferay 埋め込み部品からのhttpsへの遷移に失敗する

application.properties に、こんな↓↓一行を追記すれば良い
server.tomcat.protocol-header=x-forwarded-proto

tag.
x-forwarded-proto liferay http https tomcat Spring Springboot 

ref.
Fixing Mixed Content Warnings in Liferay DXP, October 27, 2016
http://www.xtivia.com/liferay-dxp-fixing-mixed-content-warnings/

***
### [開発] BPMN と Activiti

BPMN 超入門
https://www.questetra.com/ja/features/modeling/bpmn-introduction/

【今日から始める】BPMNモデリングの3つのポイント
https://kashika.biz/bpmn-1/

オープンソースのワークフローエンジン「Activiti」入門
https://codezine.jp/article/detail/7251

Activiti BPMN 2.0 Platform
https://www.activiti.org/


***
### [開発] BootstrapなkeywordsというかJavaScriptというかjQuery
Masonry
affix
scrollspy
tab

ref.
Bootstrap3日本語リファレンス
http://bootstrap3.cyberlab.info/javascript/

***
### [開発] Masonryで動的なタイル画面を作りたい

大きさの異なる複数のブロックを隙間無くタイル状(レンガ状)に自動整列してくれる素敵な輩、
Masonry
Cascading grid layout library
https://masonry.desandro.com/
MIT License

CDN
<script src="https://unpkg.com/masonry-layout@4/dist/masonry.pkgd.min.js"></script>
<!-- or -->
<script src="https://unpkg.com/masonry-layout@4/dist/masonry.pkgd.js"></script>

ref.
Masonryの使い方：サイズの異なるBOXをタイル状に整列
https://allabout.co.jp/gm/gc/402549/

***
### 

***
