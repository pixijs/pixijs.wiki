<!doctype html>
<html class="no-js" lang="">

<head>
  <meta charset="utf-8">
  <title></title>
  <meta name="description" content="">
  <meta name="viewport" content="width=device-width, initial-scale=1">

  <link rel="manifest" href="site.webmanifest">
  <link rel="apple-touch-icon" href="icon.png">
  <!-- Place favicon.ico in the root directory -->

  <link rel="stylesheet" href="css/normalize.css">
  <link rel="stylesheet" href="css/main.css">

  <meta name="theme-color" content="#fafafa">
  <script src="js/vendor/modernizr-3.7.1.min.js"></script>
  <script src="https://code.jquery.com/jquery-3.4.1.min.js" integrity="sha256-CSXorXvZcTkaix6Yvo6HppcZGetbYMGWSFlBw8HfCJo=" crossorigin="anonymous"></script>
  <script>window.jQuery || document.write('<script src="js/vendor/jquery-3.4.1.min.js"><\/script>')</script>
  <script src="js/plugins.js"></script>
  <script src="js/main.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pixi.js/4.5.1/pixi.min.js"></script>

  <!-- Google Analytics: change UA-XXXXX-Y to be your site's ID. -->
  <script>
      window.ga = function () { ga.q.push(arguments) }; ga.q = []; ga.l = +new Date;
      ga('create', 'UA-XXXXX-Y', 'auto'); ga('set','transport','beacon'); ga('send', 'pageview')
  </script>
  <script src="https://www.google-analytics.com/analytics.js" async></script>

</head>

<body>
  <!--[if IE]>
    <p class="browserupgrade">You are using an <strong>outdated</strong> browser. Please <a href="https://browsehappy.com/">upgrade your browser</a> to improve your experience and security.</p>
  <![endif]-->

  <!-- Add your site or application content here -->
  <p>Hello world! This is HTML5 Boilerplate.</p>
  <script>
      // PIXI.Containerを作成(建築の基礎部分)
      const app = new PIXI.Application();

      // DOMにCanvasエレメントを描画
      document.body.appendChild(app.view);

      // texture をロード
      app.loader.add('sora', 'img/sora.png').load((loader, resources) => {
          //  'sora.png' imageを Spriteとして作成
          const sora = new PIXI.Sprite(resources.sora.texture);

          // soraをｘ軸、y軸指定で中央に配置
          sora.x = app.renderer.width / 2;
          sora.y = app.renderer.height / 2;

          // Rotate around the center
          sora.anchor.x = 0.5;
          sora.anchor.y = 0.5;

          // ステージにソラを追加
          app.stage.addChild(sora);

          // フレームごとに呼び出される部分
          app.ticker.add(() => {
              // フレーム毎にソラをちょいと回転させる
              sora.rotation += 0.01;
          });
      });
  </script>

</body>

</html>
