Welcome to the Tredingpeebal.github.io wiki!
<!DOCTYPE html>
<html>
<head>
	<title>INDINA FLAG</title>
	<style type="text/css">
		body{
			margin: 0px;
			padding: 0px;
			overflow: hidden;
		}
		.main{
			position: absolute;
			top: 13%;
			left: 20%;
			width: 700px;
			height: 400px;
			background: #faf5f3;
			box-shadow: 5px 5px 88px 5px lightgray,
			-5px -5px 88px 5px lightgray;
			transform-origin: left;
			transform: perspective(100px) skew(20deg);
		}
		.one{
			width: 100%;
			height: 100px;
			background: #FF9933;
		}
		.two{
			position: absolute;
			top: 50%;
			left: 50%;
			transform: translate(-50%,-50%);
			z-index: 1;

		}
		.two img{
			position: relative;
			top: 1.5px;
			height: 210px;
			animation: banim 2s linear infinite;
		}
		@keyframes banim{
			0%{
				transform: rotate(0);
			}
			100%{
				transform: rotate(360deg);
			}
		}
		.three{
			position: absolute;
			left: 0;
			bottom: 0;
			width: 100%;
			height: 100px;
			background: #138808;
		}
		h1{
			padding: 10px;
			font-family: sans-serif;
			letter-spacing: 2px;
			color: #111;
			background: lightgray;
			opacity: 0.8;
			font-size: 40px;
			white-space: nowrap;
			border-top-right-radius: 10%;
			border-right: 20px groove black;
			overflow: hidden;
			animation: txt 5s linear forwards;
		}
		@keyframes txt{
			0%{
				width: 0ch;
			}
			100%{
				width: 28ch;
			}

		}

	</style>
</head>
<body>
	<div class="main">
		<div class="one"></div>
		<div class="two">
			<img src="ashokchakra.png">
		</div>
		<div class="three">
			<h1>HAPPY INDEPENDENCE DAY</h1>
		</div>
	</div>

</body>
</html>