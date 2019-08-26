Welcome to the INX-master-multi wiki!


<!doctype html>  

<!--[if IEMobile 7 ]> <html lang="en-US" xmlns:fb="http://ogp.me/ns/fb#" xmlns:addthis="http://www.addthis.com/help/api-spec" class="no-js iem7"> <![endif]-->
<!--[if lt IE 7 ]> <html lang="en-US" xmlns:fb="http://ogp.me/ns/fb#" xmlns:addthis="http://www.addthis.com/help/api-spec"  class="no-js ie6"> <![endif]-->
<!--[if IE 7 ]>    <html lang="en-US" xmlns:fb="http://ogp.me/ns/fb#" xmlns:addthis="http://www.addthis.com/help/api-spec"  class="no-js ie7"> <![endif]-->
<!--[if IE 8 ]>    <html lang="en-US" xmlns:fb="http://ogp.me/ns/fb#" xmlns:addthis="http://www.addthis.com/help/api-spec"  class="no-js ie8"> <![endif]-->
<!--[if (gte IE 9)|(gt IEMobile 7)|!(IEMobile)|!(IE)]><!--><html lang="en-US" xmlns:fb="http://ogp.me/ns/fb#" xmlns:addthis="http://www.addthis.com/help/api-spec"  class="no-js"><!--<![endif]-->
	
	<head>
		<meta charset="utf-8">
		<meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
		<title>MultiChain JSON-RPC API commands | MultiChain</title>	
		<meta name="viewport" content="width=device-width, initial-scale=1.0">
  		<link rel="pingback" href="https://www.multichain.com/xmlrpc.php">

		<!-- wordpress head functions -->
				<script type="text/javascript">
			window._wpemojiSettings = {"baseUrl":"https:\/\/s.w.org\/images\/core\/emoji\/72x72\/","ext":".png","source":{"concatemoji":"https:\/\/www.multichain.com\/wp-includes\/js\/wp-emoji-release.min.js?ver=4.2.2"}};
			!function(a,b,c){function d(a){var c=b.createElement("canvas"),d=c.getContext&&c.getContext("2d");return d&&d.fillText?(d.textBaseline="top",d.font="600 32px Arial","flag"===a?(d.fillText(String.fromCharCode(55356,56812,55356,56807),0,0),c.toDataURL().length>3e3):(d.fillText(String.fromCharCode(55357,56835),0,0),0!==d.getImageData(16,16,1,1).data[0])):!1}function e(a){var c=b.createElement("script");c.src=a,c.type="text/javascript",b.getElementsByTagName("head")[0].appendChild(c)}var f,g;c.supports={simple:d("simple"),flag:d("flag")},c.DOMReady=!1,c.readyCallback=function(){c.DOMReady=!0},c.supports.simple&&c.supports.flag||(g=function(){c.readyCallback()},b.addEventListener?(b.addEventListener("DOMContentLoaded",g,!1),a.addEventListener("load",g,!1)):(a.attachEvent("onload",g),b.attachEvent("onreadystatechange",function(){"complete"===b.readyState&&c.readyCallback()})),f=c.source||{},f.concatemoji?e(f.concatemoji):f.wpemoji&&f.twemoji&&(e(f.twemoji),e(f.wpemoji)))}(window,document,window._wpemojiSettings);
		</script>
		<style type="text/css">
img.wp-smiley,
img.emoji {
	display: inline !important;
	border: none !important;
	box-shadow: none !important;
	height: 1em !important;
	width: 1em !important;
	margin: 0 .07em !important;
	vertical-align: -0.1em !important;
	background: none !important;
	padding: 0 !important;
}
</style>
<link rel='stylesheet' id='bootstrap-css'  href='https://www.multichain.com/wp-content/themes/wordpress-bootstrap-master/library/css/bootstrap.css?ver=1.0' type='text/css' media='all' />
<link rel='stylesheet' id='wpbs-style-css'  href='https://www.multichain.com/wp-content/themes/wordpress-bootstrap-master/style.css?ver=1.0' type='text/css' media='all' />
<link rel='stylesheet' id='wp-add-custom-css-css'  href='https://www.multichain.com?display_custom_css=css&#038;ver=4.2.2' type='text/css' media='all' />
<script type='text/javascript' src='https://www.multichain.com/wp-includes/js/jquery/jquery.js?ver=1.11.2'></script><script>jQueryWP = jQuery;</script>
<script type='text/javascript' src='https://www.multichain.com/wp-includes/js/jquery/jquery-migrate.min.js?ver=1.2.1'></script>
<script type='text/javascript' src='https://www.multichain.com/wp-content/themes/wordpress-bootstrap-master/library/js/bootstrap.min.js?ver=1.2'></script>
<script type='text/javascript' src='https://www.multichain.com/wp-content/themes/wordpress-bootstrap-master/library/js/scripts.js?ver=1.2'></script>
<script type='text/javascript' src='https://www.multichain.com/wp-content/themes/wordpress-bootstrap-master/library/js/modernizr.full.min.js?ver=1.2'></script>
<link rel='canonical' href='https://www.multichain.com/developers/json-rpc-api/' />
<link rel='shortlink' href='https://www.multichain.com/?p=83' />
		<!-- end of wordpress head -->
		<!-- IE8 fallback moved below head to work properly. Added respond as well. Tested to work. -->
			<!-- media-queries.js (fallback) -->
		<!--[if lt IE 9]>
			<script src="http://css3-mediaqueries-js.googlecode.com/svn/trunk/css3-mediaqueries.js"></script>			
		<![endif]-->

		<!-- html5.js -->
		<!--[if lt IE 9]>
			<script src="http://html5shim.googlecode.com/svn/trunk/html5.js"></script>
		<![endif]-->	
		
			<!-- respond.js -->
		<!--[if lt IE 9]>
		          <script type='text/javascript' src="http://cdnjs.cloudflare.com/ajax/libs/respond.js/1.4.2/respond.js"></script>
		<![endif]-->	

<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','//www.google-analytics.com/analytics.js','ga');

  ga('create', 'UA-1165533-16', 'auto');
  ga('require', 'GTM-WXGZXVH');
  ga('send', 'pageview');

</script>

	</head>
	
	<body class="page page-id-83 page-child parent-pageid-55 page-template page-template-page-full-width page-template-page-full-width-php">
				
		<header role="banner">
				
			<div class="navbar navbar-default navbar-fixed-top">
				<div class="container">
          
					<div class="navbar-header">
						<button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-responsive-collapse">
							<span class="icon-bar"></span>
							<span class="icon-bar"></span>
							<span class="icon-bar"></span>
						</button>

						<a class="navbar-brand" title="Open source blockchain platform" href="https://www.multichain.com"><img src="/assets/multichain-temp-logo-228x48.png" alt="MultiChain"></a>
					</div>

					<div class="collapse navbar-collapse navbar-responsive-collapse">
						<ul id="menu-main" class="nav navbar-nav"><li id="menu-item-101" class="dropdown menu-item menu-item-type-post_type menu-item-object-page menu-item-has-children"><a href="https://www.multichain.com/download-install/">Download<b class="caret"></b></a>
<ul class="dropdown-menu">
	<li id="menu-item-104" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/download-install/">Download and Install</a></li>
	<li id="menu-item-102" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/getting-started/">Getting Started</a></li>
	<li id="menu-item-5499" class="menu-item menu-item-type-custom menu-item-object-custom"><a href="https://github.com/MultiChain/multichain-explorer">MultiChain Explorer</a></li>
	<li id="menu-item-2660" class="menu-item menu-item-type-custom menu-item-object-custom"><a href="https://github.com/MultiChain/multichain-web-demo">MultiChain Web Demo</a></li>
	<li id="menu-item-5470" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/version-1/">MultiChain 1.0</a></li>
	<li id="menu-item-3080" class="menu-item menu-item-type-custom menu-item-object-custom"><a href="https://github.com/MultiChain/multichain">Source Code</a></li>
</ul>
</li>
<li id="menu-item-103" class="dropdown menu-item menu-item-type-post_type menu-item-object-page current-page-ancestor current-menu-ancestor current-menu-parent current-page-parent current_page_parent current_page_ancestor menu-item-has-children"><a href="https://www.multichain.com/developers/">Developers<b class="caret"></b></a>
<ul class="dropdown-menu">
	<li id="menu-item-105" class="menu-item menu-item-type-post_type menu-item-object-page current-page-ancestor current-page-parent"><a href="https://www.multichain.com/developers/">Developer overview</a></li>
	<li id="menu-item-127" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/creating-connecting/">Creating and connecting</a></li>
	<li id="menu-item-128" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/blockchain-parameters/">Blockchain parameters</a></li>
	<li id="menu-item-129" class="menu-item menu-item-type-post_type menu-item-object-page current-menu-item page_item page-item-83 current_page_item"><a href="https://www.multichain.com/developers/json-rpc-api/">API commands</a></li>
	<li id="menu-item-3387" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/api-errors/">Error codes /messages</a></li>
	<li id="menu-item-5451" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/smart-filters/">Smart filters</a></li>
	<li id="menu-item-291" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/runtime-parameters/">Runtime parameters</a></li>
	<li id="menu-item-3016" class="dropdown menu-item menu-item-type-custom menu-item-object-custom menu-item-has-children"><a href="/developers/#tutorials">Tutorials<b class="caret"></b></a>
	<ul class="dropdown-menu">
		<li id="menu-item-3124" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/permissions-consensus/">Permissions consensus</a></li>
		<li id="menu-item-3281" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/asset-reissuance/">Asset reissuance</a></li>
		<li id="menu-item-3246" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/atomic-exchange-transactions/">Atomic exchanges</a></li>
		<li id="menu-item-3017" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/stream-confidentiality/">Stream confidentiality</a></li>
		<li id="menu-item-3196" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/external-key-management/">External key management</a></li>
		<li id="menu-item-3075" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/multisignature-transactions/">Multisignatures</a></li>
		<li id="menu-item-1757" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/raw-transactions/">Raw transactions</a></li>
	</ul>
</li>
	<li id="menu-item-4324" class="dropdown menu-item menu-item-type-custom menu-item-object-custom menu-item-has-children"><a href="/developers/#production">Production<b class="caret"></b></a>
	<ul class="dropdown-menu">
		<li id="menu-item-4416" class="menu-item menu-item-type-custom menu-item-object-custom"><a href="/developers/blockchain-parameters/#production">Production parameters</a></li>
		<li id="menu-item-5314" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/performance-optimization/">Performance optimization</a></li>
		<li id="menu-item-4412" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/upgrading-nodes-chains/">Node and chain upgrades</a></li>
		<li id="menu-item-4433" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/backing-up-restoring-nodes/">Node backup and restore</a></li>
		<li id="menu-item-4029" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/cold-nodes-wallets/">Cold nodes and wallets</a></li>
		<li id="menu-item-4320" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/clustering-high-availability/">High availability clusters</a></li>
	</ul>
</li>
	<li id="menu-item-1092" class="dropdown menu-item menu-item-type-custom menu-item-object-custom menu-item-has-children"><a href="/developers/#advanced">Advanced topics<b class="caret"></b></a>
	<ul class="dropdown-menu">
		<li id="menu-item-130" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/permissions-management/">Permissions management</a></li>
		<li id="menu-item-131" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/native-assets/">Native assets</a></li>
		<li id="menu-item-2602" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/data-streams/">Data streams</a></li>
		<li id="menu-item-5540" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/inline-metadata/">Inline metadata</a></li>
		<li id="menu-item-925" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/address-key-format/">Address and key format</a></li>
		<li id="menu-item-132" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/mining-block-signatures/">Block signatures</a></li>
		<li id="menu-item-133" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/developers/peer-handshaking/">Peer-to-peer handshaking</a></li>
	</ul>
</li>
	<li id="menu-item-5472" class="dropdown menu-item menu-item-type-post_type menu-item-object-page menu-item-has-children"><a href="https://www.multichain.com/version-1/">MultiChain 1.0<b class="caret"></b></a>
	<ul class="dropdown-menu">
		<li id="menu-item-5473" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/version-1/json-rpc-api/">API commands</a></li>
		<li id="menu-item-5475" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/version-1/blockchain-parameters/">Blockchain parameters</a></li>
		<li id="menu-item-5474" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/version-1/runtime-parameters/">Runtime parameters</a></li>
	</ul>
</li>
</ul>
</li>
<li id="menu-item-652" class="menu-item menu-item-type-custom menu-item-object-custom"><a href="/qa/">Q&#038;A</a></li>
<li id="menu-item-315" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/blog/">Blog</a></li>
<li id="menu-item-5715" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/enterprise/">Enterprise</a></li>
<li id="menu-item-4781" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/pricing/">Pricing</a></li>
<li id="menu-item-2550" class="dropdown menu-item menu-item-type-post_type menu-item-object-page menu-item-has-children"><a href="https://www.multichain.com/platform-partners/">Partners<b class="caret"></b></a>
<ul class="dropdown-menu">
	<li id="menu-item-3825" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/platform-partners/">Platform partners</a></li>
	<li id="menu-item-3826" class="menu-item menu-item-type-post_type menu-item-object-page"><a href="https://www.multichain.com/product-partners/">Product partners</a></li>
</ul>
</li>
<li id="menu-item-109" class="menu-item menu-item-type-post_type menu-item-object-page"><a target="_blank" href="http://twitter.com/CoinSciences"> </a></li>
</ul>
												<form class="navbar-form navbar-right" role="search" method="get" id="searchform" action="https://www.multichain.com/">
							<div class="form-group">
								<input name="s" id="s" type="text" class="search-query form-control" autocomplete="off" placeholder="Search" data-provide="typeahead" data-items="4" data-source=''>
							</div>
						</form>
											</div>

				</div> <!-- end .container -->
			</div> <!-- end .navbar -->
		
		</header> <!-- end header -->
		
		<div class="container">
			
			<div id="content" class="clearfix row">
			
				<div id="main" class="col col-xs-12 col-lg-10 col-lg-offset-1 clearfix" role="main">

										
					<article id="post-83" class="clearfix post-83 page type-page status-publish hentry" role="article">
						
						<header>
							
							<div class="page-header"><h1>MultiChain JSON-RPC API commands</h1></div>
						
						</header> <!-- end article header -->
					
						<section class="post_content">
							<p class="lead">Controlling MultiChain from the command line or your application</p>
<p style="background:#ddf; padding:0.5em 1em; margin:1em -1em;"><em>Note: This page has been updated for MultiChain 2.0 &ndash; documentation for the <a href="/version-1/json-rpc-api/">MultiChain 1.0 API</a> is still available.</em></p>
<h4>Accessing the API</h4>
<p>To access MultiChain&#8217;s API, use the included <code>multichain-cli</code> command-line tool or any other JSON-RPC client with <a href="https://en.wikipedia.org/wiki/Basic_access_authentication">basic access authentication</a>. (MultiChain is compatible with any API library developed for Bitcoin Core.)</p>
<p>The API credentials for each blockchain are stored in the <code>~/.multichain/[chain-name]/multichain.conf</code> file and read by <code>multichain-cli</code>. These credentials are randomly generated the first time that <code>multichaind</code> is called for that chain. (Note that you can change this <code>~/.multichain/</code> path using the <code>-datadir=</code> option, and <code>%APPDATA%\MultiChain\</code> is the equivalent on Windows.)</p>
<p>You can use <code>multichain-cli</code> to send a single API command in the following form:</p>
<p><code>multichain-cli [chain-name] [command] [parameters...]</code></p>
<p>Alternatively, on Linux you can use <code>multichain-cli</code> in interactive mode, to send multiple commands in a single session:</p>
<p><code>multichain-cli [chain-name]</code></p>
<p>Each command is then entered in the <code>[command] [parameters...]</code> form. To end the session, type <code>bye</code>, <code>exit</code>, <code>quit</code> or <code>Control-D</code>.</p>
<style>
.enterprise {background:#fcf3cf;}
</style>
<div class="by-category">
<h4>List of API commands by category &ndash; <a href="#" id="click-alphabetical">view alphabetically</a></h4>
<p>All optional parameters below are denoted in <code>(round brackets)</code> with non-empty default values indicated after the <code>=</code> symbol. Any commands, parameters and functionality which require <a href="/enterprise/">MultiChain Enterprise</a> are <span class="enterprise">highlighted like this</span>. See also the list of <a href="/developers/api-errors/">error codes and messages</a>.</p>
<h5>General utilities</h5>
<table>
<tr>
<td><strong>Command</strong></td>
<td><strong>Parameters</strong></td>
<td><strong>Description</strong></td>
</tr>
<tr class="api">
<td><code>getblockchainparams</code></td>
<td><code>(display-names=true)<br/>(with-upgrades=true)</code></td>
<td>Returns a list of values of this <a href="/developers/blockchain-parameters/">blockchain&#8217;s parameters</a>. Use <code>display-names</code> to set whether parameters are shown with display names (with hyphens) or canonical names (without hyphens). Use <code>with-upgrades</code> to set whether to show the chain&#8217;s latest parameters (after any upgrades) or its original parameters (in the genesis block). Note that as of MultiChain 1.0.1, only the protocol version can be upgraded.</td>
</tr>
<tr class="api">
<td><code>getruntimeparams</code></td>
<td><code></code></td>
<td>Returns a selection of this node&#8217;s <a href="/developers/runtime-parameters/">runtime parameters</a>, which are set when the node starts up. Some parameters can be modified while MultiChain is running using <code>setruntimeparam</code>.</td>
</tr>
<tr class="api">
<td><code>setruntimeparam</code></td>
<td><code>param value</code></td>
<td>Sets the <a href="/developers/runtime-parameters/">runtime parameter</a> <code>param</code> to <code>value</code> and immediately applies the change. Currently supported parameters: <code style="white-space:normal;">acceptfiltertimeout autosubscribe bantx handshakelocal hideknownopdrops lockadminminerounds lockblock lockinlinemetadata maxshowndata maxqueryscanitems mineemptyrounds miningrequirespeers miningturnover sendfiltertimeout</code>. From MultiChain 2.0.2, use the <code>storeruntimeparams</code> <a href="/developers/runtime-parameters/">runtime parameter</a> to persistently store these changes for future launches of MultiChain.</td>
</tr>
<tr class="api">
<td><code>getinfo</code></td>
<td><code></code></td>
<td>Returns general information about this node and blockchain. MultiChain adds some fields to Bitcoin Core&#8217;s response, giving the blockchain&#8217;s <code>chainname</code>, <code>description</code>, <code>protocol</code>, peer-to-peer <code>port</code>. There are also <code>incomingpaused</code> and <code>miningpaused</code> fields &ndash; see the <code>pause</code> command. The <code>burnaddress</code> is an address with no known private key, to which assets can be sent to make them provably unspendable. The <code>nodeaddress</code> can be passed to other nodes for connecting. The <code>setupblocks</code> field gives the length in blocks of the <a href="/developers/blockchain-parameters/#setup">setup phase</a> in which some consensus constraints are not applied.</td>
</tr>
<tr class="api">
<td><code>help</code></td>
<td><code></code></td>
<td>Returns a list of available API commands, including MultiChain-specific commands.</td>
</tr>
<tr class="api">
<td><code>stop</code></td>
<td><code></code></td>
<td>Shuts down the this blockchain node, i.e. stops the <code>multichaind</code> process.</td>
</tr>
</table>
<h5>Managing wallet addresses</h5>
<table>
<tr class="api">
<td><code>addmultisigaddress</code></td>
<td><code>nrequired ["key", ...]</code></td>
<td>Creates a pay-to-scripthash (P2SH) multisig address and adds it to the wallet. Funds sent to this address can only be spent by transactions signed by <code>nrequired</code> of the specified keys. Each <code>key</code> can be a full public key, or an address if the corresponding key is in the node&#8217;s wallet. (Public keys for a wallet&#8217;s addresses can be obtained using the <code>getaddresses</code> call with <code>verbose=true</code>.) Returns the P2SH address.</td>
</tr>
<tr class="api">
<td><code>getaddresses</code></td>
<td><code>(verbose=false)</code></td>
<td>Returns a list of addresses in this node&#8217;s wallet. Set <code>verbose</code> to <code>true</code> to get more information about each address, formatted like the output of the <code>validateaddress</code> command. For more control see the new <code>listaddresses</code> command.</td>
</tr>
<tr class="api">
<td><code>getnewaddress</code></td>
<td><code></code></td>
<td>Returns a new address whose private key is added to the wallet.</td>
</tr>
<tr class="api">
<td><code>importaddress</code></td>
<td><code>address(es) (label)<br/>(rescan=true)</code></td>
<td>Adds <code>address</code> (or an array of addresses) to the wallet, without an associated private key. This creates one or more <a href="https://bitcoin.org/en/glossary/watch-only-address">watch-only addresses</a>, whose activity and balance can be retrieved via various APIs (e.g. with the <code>includeWatchOnly</code> parameter), but whose funds cannot be spent by this node. The <code>rescan</code> parameter controls whether and how the blockchain is rescanned for transactions relating to all wallet addresses, including these new ones. Pass <code>true</code> to rescan the entire chain, <code>false</code> to skip rescanning, and from version 1.0.5, a positive integer to rescan from that block number or a negative integer to rescan that many recent blocks. Returns <code>null</code> if successful.</td>
</tr>
<tr class="api">
<td><code>listaddresses</code></td>
<td><code>(addresses=*) (verbose=false)</br>(count=MAX) (start=-count)</code></td>
<td>Returns information about the addresses in the wallet. Provide one or more addresses (comma-delimited or as an array) to retrieve information about specific addresses only, or use <code>*</code> for all addresses in the wallet. Use <code>count</code> and <code>start</code> to retrieve part of the list only, with negative <code>start</code> values (like the default) indicating the most recently created addresses.</td>
</tr>
</table>
<h5>Working with non-wallet addresses</h5>
<table>
<tr class="api">
<td><code>createkeypairs</code></td>
<td><code>(count=1)</code></td>
<td>Generates one or more public/private key pairs, which are not stored in the wallet or drawn from the node&#8217;s key pool, ready for external key management. For each key pair, the <code>address</code>, <code>pubkey</code> (as embedded in transaction inputs) and <code>privkey</code> (used for signatures) is provided.</td>
</tr>
<tr class="api">
<td><code>createmultisig</code></td>
<td><code>nrequired<br/>["key", ...]</code></td>
<td>Creates a pay-to-scripthash (P2SH) multisig address. Funds sent to this address can only be spent by transactions signed by <code>nrequired</code> of the specified keys. Each <code>key</code> can be a full hexadecimal public key, or an address if the corresponding key is in the node&#8217;s wallet. Returns an object containing the P2SH address and corresponding redeem script.</td>
</tr>
<tr class="api">
<td><code>validateaddress</code></td>
<td><code>address|<br/>privkey|pubkey</code></td>
<td>Returns information about <code>address</code>, or the address corresponding to the specified <code>privkey</code> private key or <code>pubkey</code> public key, including whether this node has the address&#8217;s private key in its wallet.</td>
</tr>
</table>
<h5>Permissions management</h5>
<table>
<tr class="api">
<td><code>grant</code></td>
<td><code>addresses permissions<br/>(native-amount=0)<br/>(start-block) (end-block)<br/>(comment) (comment-to)</code></td>
<td>Grants <code>permissions</code> to <code>addresses</code>, a comma-separated list of addresses. For global permissions, set <code>permissions</code> to one of <code>connect</code>, <code>send</code>, <code>receive</code>, <code>create</code>, <code>issue</code>, <code>mine</code>, <code>activate</code>, <code>admin</code>, or a comma-separated list thereof. For per-asset or per-stream permissions, use the form <code>asset.issue,send,receive,activate,admin</code> or <code>stream.write,read,activate,admin</code> where <code>asset</code> or <code>stream</code> is an asset or stream name, ref or creation txid. (Each <code>grant</code> command can only assign global permissions, or permissions for a single asset or stream.) If the chain uses a native currency, you can send some to each recipient using the <code>native-amount</code> parameter. Returns the txid of the grant transaction sent. For more information, see <a href="/developers/permissions-management/">permissions management</a>.</td>
</tr>
<tr class="api">
<td><code>grantfrom</code></td>
<td><code>from-address to-addresses<br/>permissions (native-amount=0)<br/>(start-block) (end-block)<br/>(comment) (comment-to)</code></td>
<td>This works like <code>grant</code>, but with control over the <code>from-address</code> used to grant the permissions. It is useful if the node has multiple addresses with the required permissions.</td>
</tr>
<tr class="api">
<td><code>grantwithdata</code></td>
<td><code>addresses permissions<br/>metadata (native-amount=0)<br/>(start-block) (end-block)</code></td>
<td>This works like <code>grant</code>, but adds an additional transaction output containing <code>metadata</code> specified in <a href="#metadata">one of these forms</a>.</td>
</tr>
<tr class="api">
<td><code>grantwithdatafrom</code></td>
<td><code>from-address to-addresses<br/>permissions metadata<br/>(native-amount=0)<br/>(start-block) (end-block)</code></td>
<td>This works like <code>grantwithdata</code>, but with control over the <code>from-address</code> used to grant the permissions.</td>
</tr>
<tr class="api">
<td><code>listpermissions</code></td>
<td><code>(permissions=*)<br/>(addresses=*)<br/>(verbose=false)</code></td>
<td>Returns a list of all permissions which have been explicitly granted to addresses. To list information about specific global permissions, set <code>permissions</code> to one of <code>connect</code>, <code>send</code>, <code>receive</code>, <code>issue</code>, <code>mine</code>, <code>activate</code>, <code>admin</code>, or a comma-separated list thereof. Omit or pass <code>*</code> or <code>all</code> to list all global permissions. For per-asset or per-stream permissions, use the form <code>asset.issue,send,receive,activate,admin</code>, <code>stream.write,read,activate,admin</code> or <code>entity.*</code> where <code>asset</code>, <code>stream</code> or <code>entity</code> is an asset or stream name, ref or creation txid. Provide a comma-delimited list in <code>addresses</code> to list the permissions for particular addresses or <code>*</code> for all addresses. If <code>verbose</code> is <code>true</code>, the <code>admins</code> output field lists the administrator/s who assigned the corresponding permission, and the <code>pending</code> field lists permission changes which are waiting to reach <a href="/developers/permissions-management/#consensus">consensus</a>.</td>
</tr>
<tr class="api">
<td><code>revoke</code></td>
<td><code>addresses permissions<br/>(native-amount=0)<br/>(comment) (comment-to)</code></td>
<td>Revokes <code>permissions</code> from <code>addresses</code>, a comma-separated list of addresses. The <code>permissions</code> parameter works the same as for <code>grant</code>. This is equivalent to calling <code>grant</code> with <code>start-block=0</code> and <code>end-block=0</code>. Returns the txid of transaction revoking the permissions. For more information, see <a href="/developers/permissions-management/">permissions management</a>.</td>
</tr>
<tr class="api">
<td><code>revokefrom</code></td>
<td><code>from-address to-addresses<br/>permissions (native-amount=0)<br/>(comment) (comment-to)</code></td>
<td>This works like <code>revoke</code>, but with control over the <code>from-address</code> used to revoke the permissions. It is useful if the node has multiple addresses with administrator permissions.</td>
</tr>
<tr class="api">
<td><code>verifypermission</code></td>
<td><code>address<br/>permission</code></td>
<td>Checks whether the specified <code>address</code> has the specified <code>permission</code>, returning <code>true</code> or <code>false</code> as appropriate. Global permissions such as <code>connect</code> as well as per-asset or per-stream permissions such as <code>stream1.write</code> can be checked. Unlike <code>listpermissions</code>, this includes implicit permissions, e.g. even if an address has <code>admin</code> permissions only, this will return <code>true</code> for <code>send</code> permissions. This can also be used as a <a href="/developers/smart-filters/">Smart Filter callback</a> and provides less information than <code>listpermissions</code>.</td>
</tr>
</table>
<h5>Asset management</h5>
<table>
<tr class="api">
<td><code>getassetinfo</code></td>
<td><code>asset<br/>(verbose=false)</code></td>
<td>Returns information about a single asset issued on the blockchain, where <code>asset</code> is the asset name, ref or issuance txid. In assets with multiple issuance events, the top-level <code>issuetxid</code> and <code>details</code> fields refer to the first issuance only – set <code>verbose</code> to <code>true</code> for details about each of the individual issuances. This command can also be used as a <a href="/developers/smart-filters/">Smart Filter callback</a> and so excludes the node-specific information provided by <code>listassets</code>.</td>
</tr>
<tr class="api">
<td><code>issue</code></td>
<td><code>address name|params<br/>qty (units=1)<br/>(native-amount=min-per-output)<br/>(custom-fields)</code></td>
<td>Creates a new asset on the blockchain, sending the initial <code>qty</code> units to <code>address</code>. To create an asset with the default behavior, use an asset name only for <code>name|params</code>. For more control, use an object such as <code>{"name":"asset1","open":true,"restrict":"send"}</code>. If this object contains <code>"open":true</code>, then additional units of the asset can be issued via the <code>issuemore(from)</code> command in future. If this object contains <code>"restrict":"send"</code>, <code>"restrict":"receive"</code> or <code>"restrict":"send,receive"</code>, then the asset will have per-asset <code>send</code> and/or <code>receive</code> permissions. The smallest transactable unit is given by <code>units</code>, e.g. <code>0.01</code>. If the chain uses a native currency, you can send some with the new asset using the <code>native-amount</code> parameter. Pass a JSON object in the optional <code>custom-fields</code> parameter to provide extra information about the asset. Returns the txid of the issuance transaction. For more information, see <a href="/developers/native-assets/">native assets</a>.</td>
</tr>
<tr class="api">
<td><code>issuefrom</code></td>
<td><code>from-address to-address<br/>name|params qty (units=1)<br/>(native-amount=min-per-output)<br/>(custom-fields)</code></td>
<td>This works like <code>issue</code>, but with control over the <code>from-address</code> used to issue the asset. It is useful if the node has multiple addresses with <code>issue</code> permissions.</td>
</tr>
<tr class="api">
<td><code>issuemore</code></td>
<td><code>address asset qty<br/>(native-amount=min-per-output)<br/>(custom-fields)</code></td>
<td>Issues <code>qty</code> additional units of <code>asset</code>, sending them to <code>address</code>. This can only be done if the asset was issued <code>open</code> and by an address with per-asset <code>issue</code> permissions (by default, the original issuer). The <code>asset</code> can be specified using its name, ref or issuance txid – see <a href="/developers/native-assets/">native assets</a> for more information. If the chain uses a native currency, you can send some with the new asset units using the <code>native-amount</code> parameter. Pass a JSON object in the optional <code>custom-fields</code> parameter to provide extra information about the issuance event &ndash; this will not affect the original values (use <code>listassets</code> with <code>verbose=true</code> to see both sets). Returns the txid of the issuance transaction.</td>
</tr>
<tr class="api">
<td><code>issuemorefrom</code></td>
<td><code>from-address to-address<br/>asset qty<br/>(native-amount=min-per-output)<br/>(custom-fields)</code></td>
<td>This works like <code>issuemore</code>, but with control over the <code>from-address</code> used.</td>
</tr>
<tr class="api">
<td><code>listassets</code></td>
<td><code>(assets=*) (verbose=false)</br>(count=MAX) (start=-count)</code></td>
<td>Returns information about assets issued on the blockchain. Pass an asset name, ref or issuance txid in <code>assets</code> to retrieve information about one asset only, an array thereof for multiple assets, or <code>*</code> for all assets. In assets with multiple issuance events, the top-level <code>issuetxid</code> and <code>details</code> fields refer to the first issuance only &ndash; set <code>verbose</code> to <code>true</code> for details about each of the individual issuances. Use <code>count</code> and <code>start</code> to retrieve part of the list only, with negative <code>start</code> values (like the default) indicating the most recently created assets. Extra fields are shown for assets to which this node is subscribed.</td>
</tr>
</table>
<h5>Querying wallet balances and transactions</h5>
<table>
<tr class="api">
<td><code>getaddressbalances</code></td>
<td><code>address (minconf=1)<br/>(includeLocked=false)</code></td>
<td>Returns a list of all the asset balances for <code>address</code> in this node&#8217;s wallet, with at least <code>minconf</code> confirmations. Use <code>includeLocked</code> to include unspent outputs which have been locked, e.g. by a call to <code>preparelockunspent</code>.</td>
</tr>
<p>  <!--<br />
<tr>
<td><code>getassetbalances</code></td>
<td><code>(account=&quot;&quot;) (minconf=1)<br/>(includeWatchOnly=false)<br/>(includeLocked=false)</code></td>
<td>Returns a list of all the asset balances for <code>account</code> in this node's wallet, with at least <code>minconf</code> confirmations. Omit the <code>account</code> parameter or use <code>&quot;&quot;</code> for the default account – see <a href="#accounts">note about accounts</a>. Use <code>includeWatchOnly</code> to include the balance of <a href="https://bitcoin.org/en/glossary/watch-only-address">watch-only addresses</a> and <code>includeLocked</code> to include unspent outputs which have been locked, e.g. by a call to <code>preparelockunspent</code>.</td>
</tr>
<p>--></p>
<tr class="api">
<td><code>getaddresstransaction</code></td>
<td><code>address txid<br/>(verbose=false)</code></td>
<td>Provides information about transaction <code>txid</code> related to <code>address</code> in this node&#8217;s wallet, including how it affected that address&#8217;s balance. Use <code>verbose</code> to provide details of transaction inputs and outputs.</td>
</tr>
<tr class="api">
<td><code>getmultibalances</code></td>
<td><code>(addresses=*)</br>(assets=*)</br>(minconf=1)<br/>(includeWatchOnly=false)<br/>(includeLocked=false)</code></td>
<td>Returns a list of balances of the <code>addresses</code> in this node&#8217;s wallet for the specified <code>assets</code>, with at least <code>minconf</code> confirmations. The <code>addresses</code> are specified as a comma-delimited list or array, or <code>*</code> for all addresses with non-zero balances. The <code>assets</code> are specified as an array of asset names, refs or issuance txids, or <code>*</code> for all assets with non-zero balances. Use <code>includeWatchOnly</code> to include <a href="https://bitcoin.org/en/glossary/watch-only-address">watch-only addresses</a> (only relevant if <code>addresses=*</code>) and <code>includeLocked</code> to include unspent outputs which have been locked, e.g. by a call to <code>preparelockunspent</code>. The response includes a <code>total</code> of the balances shown.</td>
</tr>
<tr class="api">
<td><code>gettotalbalances</code></td>
<td><code>(minconf=1)<br/>(includeWatchOnly=false)<br/>(includeLocked=false)</code></td>
<td>Returns a list of all the asset balances in this node&#8217;s wallet, with at least <code>minconf</code> confirmations. Use <code>includeWatchOnly</code> to include the balance of <a href="https://bitcoin.org/en/glossary/watch-only-address">watch-only addresses</a> and <code>includeLocked</code> to include unspent outputs which have been locked, e.g. by a call to <code>preparelockunspent</code>.</td>
</tr>
<tr class="api">
<td><code>getwallettransaction</code></td>
<td><code>txid<br/>(includeWatchOnly=false)<br/>(verbose=false)</code></td>
<td>Provides information about transaction <code>txid</code> in this node&#8217;s wallet, including how it affected the node&#8217;s total balance. Use <code>includeWatchOnly</code> to consider <a href="https://bitcoin.org/en/glossary/watch-only-address">watch-only addresses</a> as if they belong to this wallet and <code>verbose</code> to provide details of transaction inputs and outputs.</td>
</tr>
<tr class="api">
<td><code>listaddresstransactions</code></td>
<td><code>address<br/>(count=10) (skip=0)<br/>(verbose=false)</code></td>
<td>Lists information about the <code>count</code> most recent transactions related to <code>address</code> in this node&#8217;s wallet, including how they affected that address&#8217;s balance. Use <code>skip</code> to go back further in history and <code>verbose</code> to provide details of transaction inputs and outputs.</td>
</tr>
<tr class="api">
<td><code>listwallettransactions</code></td>
<td><code>(count=10) (skip=0)<br/>(includeWatchOnly=false)<br/>(verbose=false)</code></td>
<td>Lists information about the <code>count</code> most recent transactions in this node&#8217;s wallet, including how they affected the node&#8217;s total balance. Use <code>skip</code> to go back further in history and <code>includeWatchOnly</code> to consider <a href="https://bitcoin.org/en/glossary/watch-only-address">watch-only addresses</a> as if they belong to this wallet. Use <code>verbose</code> to provide the details of transaction inputs and outputs. Note that unlike Bitcoin Core&#8217;s <code>listtransactions</code> command, the response contains one element per transaction, rather than one per transaction output.</td>
</tr>
</table>
<h5>Sending one-way payments</h5>
<table>
<tr class="api">
<td><code>send</code></td>
<td><code>address amounts<br/>(comment)<br/>(comment-to)</code></td>
<td>Sends a payment to <code>address</code>, returning the txid. The <code>amounts</code> field can specify a quantity of the native blockchain currency, some asset(s) and/or inline metadata, using <a href="#amounts">one of these forms</a>. See also <code>sendasset</code> for sending a single asset and <code>sendfrom</code> to control the address whose funds are used.</td>
</tr>
<tr class="api">
<td><code>sendasset</code></td>
<td><code>address asset qty<br/>(native-amount=min-per-output)<br/>(comment) (comment-to)</code></td>
<td>Sends <code>qty</code> of <code>asset</code> to <code>address</code>, returning the txid. The <code>asset</code> can be specified using its name, ref or issuance txid – see <a href="/developers/native-assets/">native assets</a> for more information. See also <code>sendassetfrom</code> to control the address whose funds are used, <code>send</code> for sending multiple assets in one transaction, and <code>sendfrom</code> to combine both of these.</td>
</tr>
<tr class="api">
<td><code>sendassetfrom</code></td>
<td><code>from-address to-address<br/>asset qty<br/>(native-amount=min-per-output)<br/>(comment) (comment-to)</code></td>
<td>This works like <code>sendasset</code>, but with control over the <code>from-address</code> whose funds are used. Any change from the transaction is sent back to <code>from-address</code>. See also <code>sendfrom</code> for sending multiple assets in one transaction.</td>
</tr>
<tr class="api">
<td><code>sendfrom</code></td>
<td><code>from-address to-address amounts<br/>(comment) (comment-to)</code></td>
<td>This works like <code>send</code>, but with control over the <code>from-address</code> whose funds are used. Any change from the transaction is sent back to <code>from-address</code>.</td>
</tr>
<tr class="api">
<td><code>sendwithdata</code></td>
<td><code>address amounts metadata</code></td>
<td>This works like <code>send</code>, but with an additional transaction output containing <code>metadata</code> specified in <a href="#metadata">one of these forms</a>.</td>
</tr>
<tr class="api">
<td><code>sendwithdatafrom</code></td>
<td><code>from-address to-address<br/>amounts metadata</code></td>
<td>This works like <code>sendwithdata</code>, but with control over the <code>from-address</code> whose funds are used. Any change from the transaction is sent back to <code>from-address</code>.</td>
</tr>
</table>
<h5>Atomic exchange transactions</h5>
<table>
<tr class="api">
<td><code>appendrawexchange</code></td>
<td><code>tx-hex txid vout<br/>{"asset":qty, ...}</code></td>
<td>Adds to the raw atomic exchange transaction in <code>tx-hex</code> given by a previous call to <code>createrawexchange</code> or <code>appendrawexchange</code>. This adds an offer to exchange the asset/s in output <code>vout</code> of transaction <code>txid</code> for <code>qty</code> units of <code>asset</code>, where <code>asset</code> is an asset name, ref or issuance txid (use <code>&quot;&quot;</code> as the <code>asset</code> to specify a quantity of the native currency). The <code>txid</code> and <code>vout</code> should generally be taken from <code>preparelockunspent</code> or <code>preparelockunspentfrom</code>. Multiple items can be specified within the fourth parameter to request multiple assets. Returns a raw transaction in the <code>hex</code> field alongside a <code>complete</code> field stating whether the exchange is complete (i.e. balanced) or not. If complete, the transaction can be broadcast to the network using <code>sendrawtransaction</code>. If not, it can be passed to a further counterparty, who can call <code>decoderawexchange</code> and <code>appendrawexchange</code> as appropriate.</td>
</tr>
<tr class="api">
<td><code>completerawexchange</code></td>
<td><code>tx-hex txid vout<br/>{"asset":qty, ...}<br/>(metadata)</code></td>
<td>This works like <code>appendrawexchange</code> but finalizes the exchange, preventing any further additions. (Technically, it adds a <code>SIGHASH_ALL</code> signature.) If the completed exchange is not balanced, an error is returned. Optional <code>metadata</code> can be added in an additional transaction output, signed by this user only, by specifying it in <a href="#metadata">one of these forms</a>. Returns a raw transaction in hexadecimal which can be broadcast to the network using <code>sendrawtransaction</code>.</td>
</tr>
<tr class="api">
<td><code>createrawexchange</code></td>
<td><code>txid vout<br/>{"asset":qty, ...}</code></td>
<td>Creates a new atomic exchange transaction which offers to exchange the asset/s in output <code>vout</code> of transaction <code>txid</code> for <code>qty</code> units of <code>asset</code>, where <code>asset</code> is an asset name, ref or issuance txid (use <code>&quot;&quot;</code> as the <code>asset</code> to specify a quantity of the native currency). The <code>txid</code> and <code>vout</code> should generally be taken from the response to <code>preparelockunspent</code> or <code>preparelockunspentfrom</code>. Multiple items can be specified within the third parameter to request multiple assets. Returns a raw partial transaction in hexadecimal which can be passed to the counterparty, who can call <code>decoderawexchange</code> and <code>appendrawexchange</code> as appropriate.</td>
</tr>
<tr class="api">
<td><code>decoderawexchange</code></td>
<td><code>tx-hex<br/>(verbose=false)</code></td>
<td>Decodes the raw exchange transaction in <code>tx-hex</code>, given by a previous call to <code>createrawexchange</code> or <code>appendrawexchange</code>. Returns details on the offer represented by the exchange and its present state. The <code>offer</code> field in the response lists the quantity of native currency and/or assets which are being offered for exchange. The <code>ask</code> field lists the native currency and/or assets which are being asked for. The <code>candisable</code> field specifies whether this wallet can disable the exchange transaction by double-spending against one of its inputs. The <code>cancomplete</code> field specifies whether this wallet has the assets required to complete the exchange. The <code>complete</code> field specifies whether the exchange is already complete (i.e. balanced) and ready for sending. If <code>verbose</code> is <code>true</code> then all of the individual stages in the exchange are listed. Other fields relating to fees are only relevant for blockchains which use a native currency.</td>
</tr>
<tr class="api">
<td><code>disablerawtransaction</code></td>
<td><code>tx-hex</code></td>
<td>Sends a transaction to disable the offer of exchange in <code>tx-hex</code>, returning the txid. This is achieved by spending one of the exchange transaction&#8217;s inputs and sending it back to the wallet. To check whether this can be used on an exchange transaction, check the <code>candisable</code> field of the output of <code>decoderawexchange</code>.</td>
</tr>
<tr class="api">
<td><code>preparelockunspent</code></td>
<td><code>{"asset":qty, ...}<br/>(lock=true)</code></td>
<td>Prepares an unspent transaction output (useful for building atomic exchange transactions) containing <code>qty</code> units of <code>asset</code>, where <code>asset</code> is an asset name, ref or issuance txid (use <code>&quot;&quot;</code> as the <code>asset</code> to specify a quantity of the native currency). Multiple items can be specified within the first parameter to include several assets within the output. The output will be locked against automatic selection for spending unless the optional <code>lock</code> parameter is set to <code>false</code>. Returns the <code>txid</code> and <code>vout</code> of the prepared output.</td>
</tr>
<tr class="api">
<td><code>preparelockunspentfrom</code></td>
<td><code>from-address<br/>{"asset":qty, ...}<br/>(lock=true)</code></td>
<td>This works like <code>preparelockunspent</code>, but with control over the <code>from-address</code> whose funds are used to prepare the unspent transaction output. Any change from the transaction is send back to <code>from-address</code>.</td>
</tr>
</table>
<h5>Stream management</h5>
<table>
<tr class="api">
<td><code>create</code></td>
<td><code>type=stream name<br/>restrictions<br/>(custom-fields)</code></td>
<td>Creates a new stream on the blockchain called <code>name</code>. Pass the value <code>"stream"</code> in the <code>type</code> parameter (the <code>create</code> API can also be used to create upgrades and filters). Pass an object such as <code>{"restrict":"offchain,onchain,write,read"}</code> in <code>restrictions</code> to restrict some activites, where <code>offchain</code> disallows publishing off-chain items, <code>onchain</code> disallows publishing on-chain items, <code>write</code> restricts writing to addresses with per-stream <code>write</code> permissions, and <code>read</code> restricts reading to addresses with per-stream <code>read</code> permissions. <span class="enterprise">(Writing and reading in streams with <code>read</code> permissions requires <a href="/enterprise/">MultiChain Enterprise</a>, but any node can create these streams and manage their permissions.)</span> Include <code>"salted":true</code> in <code>restrictions</code> to include <a href="https://en.wikipedia.org/wiki/Salt_(cryptography)">random salt</a> in all offchain chunks, to protect against <a href="https://en.wikipedia.org/wiki/Dictionary_attack">dictionary attacks</a> and ensure each chunk hash is unique. Read-restricted streams automatically use salting and disallow on-chain items. Pass a JSON object in the optional <code>custom-fields</code> parameter to provide extra information about the stream. Returns the txid of the transaction creating the stream.</td>
</tr>
<tr class="api">
<td><code>createfrom</code></td>
<td><code>from-address<br/>type=stream<br/>name open|params<br/>(custom-fields)</code></td>
<td>This works like <code>create</code>, but with control over the <code>from-address</code> used to create the stream. It is useful if the node has multiple addresses with <code>create</code> permissions.</td>
</tr>
<tr class="api">
<td><code>getstreaminfo</code></td>
<td><code>stream<br/>(verbose=false)</code></td>
<td>Returns information about a single stream created on the blockchain, where <code>stream</code> is the stream name, ref or creation txid. Set <code>verbose</code> to <code>true</code> for the stream&#8217;s creator addresses. This command can also be used as a <a href="/developers/smart-filters/">Smart Filter callback</a> and so excludes the node-specific information provided by <code>liststreams</code>.</td>
</tr>
<tr class="api">
<td><code>liststreams</code></td>
<td><code>(streams=*)<br/>(verbose=false)</br>(count=MAX)<br/>(start=-count)</code></td>
<td>Returns information about streams created on the blockchain. Pass a stream name, ref or creation txid in <code>streams</code> to retrieve information about one stream only, an array thereof for multiple streams, or <code>*</code> for all streams. Use <code>count</code> and <code>start</code> to retrieve part of the list only, with negative <code>start</code> values (like the default) indicating the most recently created streams. Extra fields are shown for streams to which this node has subscribed.</td>
</tr>
</table>
<h5>Publishing stream items</h5>
<table>
<tr class="api">
<td><code>publish</code></td>
<td><code>stream key(s)<br/>data (options)</code></td>
<td>Publishes an item in <code>stream</code>, passed as a stream name, ref or creation txid. Pass a single textual key or an array thereof in the <code>key(s)</code> parameter. The <code>data</code> parameter can accept raw hexadecimal data like <code>a1b2c3d4</code>, a reference to the binary cache <code>{"cache":"Ev1HQV1aUCY"}</code>, textual data <code>{"text":"hello world"}</code> or JSON data <code>{"json":{"i":[1,2],"j":"yes"}}</code>. Pass <code>offchain</code> in the <code>options</code> parameter to publish as an off-chain stream item. Returns the txid of the transaction sent. To easily publish multiple items in a single transaction, see the <code>publishmulti(from)</code> command. </td>
</tr>
<tr class="api">
<td><code>publishfrom</code></td>
<td><code>from-address stream<br/>key(s) data (options)</code></td>
<td>This works like <code>publish</code>, but publishes the item from <code>from-address</code>. It is useful if a stream is open or the node has multiple addresses with per-stream <code>write</code> permissions.</td>
</tr>
<tr class="api">
<td><code>publishmulti</code></td>
<td><code>stream<br/>items<br/>(options)</code></td>
<td>Publishes multiple stream items in a single transaction, up to the <code>max-std-op-returns-count</code> <a href="/developers/blockchain-parameters/">blockchain parameter</a>. Set <code>stream</code> to the name, ref or creation txid of the default stream for publishing and <code>options</code> to <code>offchain</code> to publish off-chain items by default. Pass an array in <code>items</code>, each member of which takes the minimum form <code>{"key":"k1","data":"0123"}</code> or <code>{"keys":["k1","k2"],"data":"0123"}</code>. As with the regular <code>publish</code> API, each <code>data</code> field can also contain a <code>{"cache":"..."}</code> or <code>{"text":"..."}</code> or <code>{"json":...}</code> structure. Each element in <code>items</code> may also contain a <code>"for":"stream1"</code> and/or <code>"options":"offchain"</code> field to override the defaults. Returns the txid of the transaction publishing the items.</td>
</tr>
<tr class="api">
<td><code>publishmultifrom</code></td>
<td><code>from-address<br/>stream items<br/>(options)</code></td>
<td>This works like <code>publishmulti</code>, but publishes the items from <code>from-address</code>.</td>
</tr>
</table>
<h5>Managing stream and asset subscriptions</h5>
<table>
<tr class="api">
<td><code>subscribe</code></td>
<td><code>asset(s)|stream(s)<br/>(rescan=true)<br/><span class="enterprise">(parameters)</span></code></td>
<td>Instructs the node to start tracking one or more <code>asset(s)</code> or <code>stream(s)</code>. These are specified using a name, ref or creation/issuance txid, or for multiple items, an array thereof. If <code>rescan</code> is <code>true</code>, the node will reindex all items from when the assets and/or streams were created, as well as those in other subscribed entities. <span class="enterprise">To improve performance in <a href="/enterprise/">MultiChain Enterprise</a>, pass a comma-delimited string such as <code>"items,keys,retrieve"</code> in <code>parameters</code> to control which indexes are built for streams and whether to <code>retrieve</code> all off-chain items. Other options are <code style="white-space:normal;">publishers,items-local,keys-local,publishers-local</code>, where <code>-local</code> indexes are used for querying the stream with local ordering in APIs such as <code>liststreamitems</code>.</span> Returns <code>null</code> if successful. See also the <code>autosubscribe</code> <a href="/developers/runtime-parameters/">runtime parameter</a>.</td>
</tr>
<tr class="api enterprise">
<td><code>trimsubscribe</code></td>
<td><code>stream(s)<br/>parameters</code></td>
<td>Available in <a href="/enterprise/">MultiChain Enterprise</a> only. Instructs the node to stop building certain indexes for one or more <code>stream(s)</code>, specified using a name, ref or creation/issuance txid, or for multiple items, an array thereof. Pass a comma-delimited list in <code>parameters</code> containing one or more of <code style="white-space:normal;">retrieve,keys,publishers,items-local,keys-local,publishers-local</code> whose meanings are the same as for <code>subscribe</code>. It is not possible to remove the <code>items</code> index.</td>
</tr>
<tr class="api">
<td><code>unsubscribe</code></td>
<td><code>asset(s)|stream(s)<br/>(purge=false)</code></td>
<td>Instructs the node to completely stop tracking one or more <code>asset(s)</code> or <code>stream(s)</code>. Assets or streams are specified using a name, ref or creation/issuance txid, or for multiple items, an array thereof. If <code>purge</code> is <code>true</code> then any off-chain data retrieved for this stream will be purged from disk.</td>
</tr>
</table>
<h5>Querying subscribed assets</h5>
<table>
<tr class="api">
<td><code>getassettransaction</code></td>
<td><code>asset txid<br/>(verbose=false)</code></td>
<td>Retrieves a specific transaction  <code>txid</code> involving <code>asset</code>, passed as an asset name, ref or issuance txid, to which the node must be subscribed. Set <code>verbose</code> to <code>true</code> for additional information about the transaction.</td>
</tr>
<tr class="api">
<td><code>listassettransactions</code></td>
<td><code>asset (verbose=false)<br/>(count=10) (start=-count)<br/>(local-ordering=false)</code></td>
<td>Lists transactions involving <code>asset</code>, passed as an asset name, ref or issuance txid, to which the node must be subscribed. Set <code>verbose</code> to <code>true</code> for additional information about each transaction. Use <code>count</code> and <code>start</code> to retrieve part of the list only, with negative <code>start</code> values (like the default) indicating the most recent items. Set <code>local-ordering</code> to <code>true</code> to order transactions by when first seen by this node, rather than their order in the chain.</td>
</tr>
</table>
<h5>Querying subscribed streams</h5>
<table>
<tr class="api">
<td><code>getstreamitem</code></td>
<td><code>stream txid<br/>(verbose=false)</code></td>
<td>Retrieves a specific item with <code>txid</code> from <code>stream</code>, passed as a stream name, ref or creation txid, to which the node must be subscribed. Set <code>verbose</code> to <code>true</code> for additional information about the item&#8217;s transaction. If an item&#8217;s <code>data</code> is larger than the <code>maxshowndata</code> <a href="/developers/runtime-parameters/">runtime parameter</a>, it will be returned as an object whose fields can be used with <code>gettxoutdata</code>. If the transaction contains more than one item for the stream, this will return an error &ndash; use <code>liststreamtxitems</code> instead.</td>
</tr>
<tr class="api">
<td><code>getstreamkeysummary</code></td>
<td><code>stream<br/>key<br/>mode</code></td>
<td>
<p>Outputs a summary of all items in <code>stream</code> (passed as a stream name, ref or creation txid) with stream <code>key</code>. (Any items which are marked as invalid by a stream filter are not included in the summary.) The <code>mode</code> parameter is a comma-delimited list of keywords. For now, <code>mode</code> must contain <code>jsonobjectmerge</code>, which states that all JSON objects in the qualifying stream items should be merged into a single object. The merged object contains all the JSON keys from the individual objects, with the latest value for each. Optional keywords include:</p>
<ul>
<li><code>recursive</code> merges JSON sub-objects recursively.</li>
<li><code>noupdate</code> returns the first value for each JSON key instead of the last.</li>
<li><code>omitnull</code> omits JSON keys with <code>null</code> values from the response.</li>
<li><code>ignoreother</code> ignores non-JSON object items instead of giving an error.</li>
<li><code>ignoremissing</code> ignores off-chain items with missing data instead of giving an error.</li>
<li><code>firstpublishersany</code> only includes items signed by a publisher of the key&#8217;s first item.</li>
<li><code>firstpublishersall</code> only includes items signed by all publishers of the key&#8217;s first item.</li>
</ul>
<p>This API enables a stream to be efficiently used as a general-purpose database, with each stream key representing a separate entity, and each stream item representing the creation or updating of that entity.</p>
</td>
</tr>
<tr class="api">
<td><code>getstreampublishersummary</code></td>
<td><code>stream<br/>address<br/>mode</code></td>
<td>This works like <code>getstreamkeysummary</code>, except it summarizes all stream items published by <code>address</code> independent of their key, and the <code>firstpublishersany</code> and <code>firstpublishersall</code> keywords are not allowed. This API enables a stream to be efficiently used as an identity database, where each participant independently maintains their own entry.</td>
</tr>
<tr class="api">
<td><code>gettxoutdata</code></td>
<td><code>txid vout<br/>(count-bytes=INT_MAX)<br/>(start-byte=0)</code></td>
<td>Returns the data embedded or referenced (for off-chain stream items) in output <code>vout</code> of transaction <code>txid</code>, in hexadecimal. This is particularly useful if a stream item&#8217;s data is larger than the <code>maxshowndata</code> <a href="/developers/runtime-parameters/">runtime parameter</a>. For binary data only, use the <code>count-bytes</code> and <code>start-byte</code> parameters to retrieve part of the data.</td>
</tr>
<tr class="api">
<td><code>liststreamblockitems</code></td>
<td><code>stream blocks</br>(verbose=false)<br/>(count=MAX) (start=-count)</code></td>
<td>This works like <code>liststreamitems</code>, but listing items within the specified blocks only. One or more <code>blocks</code> can be specified using their heights, hashes or timestamps &ndash; see the <code>listblocks</code> command for more information.</td>
</tr>
<tr class="api">
<td><code>liststreamkeyitems</code></td>
<td><code>stream key (verbose=false)<br/>(count=10) (start=-count)<br/>(local-ordering=false)</code></td>
<td>This works like <code>liststreamitems</code>, but listing items with the given <code>key</code> only.</td>
</tr>
<tr class="api">
<td><code>liststreamkeys</code></td>
<td><code>stream (keys=*)<br/>(verbose=false)<br/>(count=MAX) (start=-count)<br/>(local-ordering=false)</code></td>
<td>Provides information about keys in <code>stream</code>, passed as a stream name, ref or creation txid. Pass a single key in <code>keys</code> to retrieve information about one key only, pass an array for multiple keys, or <code>*</code> for all keys. Set <code>verbose</code> to <code>true</code> to include information about the first and last item with each key shown. See <code>liststreamitems</code> for details of the <code>count</code>, <code>start</code> and <code>local-ordering</code> parameters.</td>
</tr>
<tr class="api">
<td><code>liststreamitems</code></td>
<td><code>stream (verbose=false)<br/>(count=10) (start=-count)<br/>(local-ordering=false)</code></td>
<td>Lists items in <code>stream</code>, passed as a stream name, ref or creation txid. Set <code>verbose</code> to <code>true</code> for additional information about each item&#8217;s transaction. Use <code>count</code> and <code>start</code> to retrieve part of the list only, with negative <code>start</code> values (like the default) indicating the most recent items. Set <code>local-ordering</code> to <code>true</code> to order items by when first seen by this node, rather than their order in the chain. If an item&#8217;s <code>data</code> is larger than the <code>maxshowndata</code> <a href="/developers/runtime-parameters/">runtime parameter</a>, it will be returned as an object whose fields can be used with <code>gettxoutdata</code>.</td>
</tr>
<tr class="api">
<td><code>liststreampublisheritems</code></td>
<td><code>stream address<br/>(verbose=false)<br/>(count=10) (start=-count)<br/>(local-ordering=false)</code></td>
<td>This works like <code>liststreamitems</code>, but listing items published by the given <code>address</code> only.</td>
</tr>
<tr class="api">
<td><code>liststreampublishers</code></td>
<td><code>stream (addresses=*)<br/>(verbose=false)<br/>(count=MAX) (start=-count)<br/>(local-ordering=false)</code></td>
<td>Provides information about publishers who have written to <code>stream</code>, passed as a stream name, ref or creation txid. Pass a single address in <code>addresses</code> to retrieve information about one publisher only, pass an array or comma-delimited list for multiple publishers, or <code>*</code> for all publishers. Set <code>verbose</code> to <code>true</code> to include information about the first and last item by each publisher shown. See <code>liststreamitems</code> for details of the <code>count</code>, <code>start</code> and <code>local-ordering</code> parameters, relevant only if <code>address=*</code>.</td>
</tr>
<tr class="api">
<td><code>liststreamqueryitems</code></td>
<td><code>stream<br/>query<br/>(verbose=false)</code></td>
<td>This works like <code>liststreamitems</code>, but listing items in <code>stream</code> which match <em>all</em> of the specified keys and/or publishers in <code>query</code>. The <code>query</code> is an object with a <code>key</code> or <code>keys</code> field, and/or a <code>publisher</code> or <code>publishers</code> field. If present, <code>key</code> and <code>publisher</code> should specify a single key or publisher respectively, whereas <code>keys</code> and <code>publishers</code> should specify arrays thereof. Note that, unlike other stream retrieval APIs, <code>liststreamqueryitems</code> cannot rely completely on prior indexing, so the <code>maxqueryscanitems</code> runtime parameter limits how many items will be scanned after using the best index. If more than this is needed, an error will be returned.</td>
</tr>
<tr class="api">
<td><code>liststreamtxitems</code></td>
<td><code>stream<br/>txid<br/>(verbose=false)</code></td>
<td>This works like <code>liststreamitems</code>, but listing items in <code>stream</code> within the given <code>txid</code> only. It should be used as a replacement for <code>getstreamitem</code> if multiple items are being published to a single stream in a single transaction.</td>
</tr>
</table>
<h5>Controlling off-chain data</h5>
<table>
<tr class="api enterprise">
<td><code>purgepublisheditems</code></td>
<td><code>items</td>
<td>Available in <a href="/enterprise/">MultiChain Enterprise</a> only. Purges selected off-chain items <em>published</em> by this node from local storage. <strong>Use with caution</strong> &ndash; this can lead to permanent data loss if no other node has retrieved the items. The <code>items</code> parameter can accept <code>all</code> for all items, a comma-delimited list or array of transaction IDs, an array of <code>{"txid":"id","vout":n}</code> transaction outputs, or a <code>{"blocks":blocks-set}</code> set of blocks (where <code>blocks-set</code> takes any format accepted by <code>listblocks</code>). Returns statistics on how many <code>chunks</code> were <code>purged</code> and their total <code>size</code>. If this node is subscribed to the stream in which a purged item appears, the item will no longer be available. However this <strong>does not purge</strong> any item <em>retrieved</em> by this node from the network, unless that item is identical to a purged published item, and neither item is salted. To avoid these collisions, create streams with <code>{"salted":true}</code>. To explicitly purge retrieved items, use <code>purgestreamitems</code>.</tr>
</tr>
<tr class="api enterprise">
<td><code>purgestreamitems</code></td>
<td><code>stream<br/>items</td>
<td>Available in <a href="/enterprise/">MultiChain Enterprise</a> only. Purges selected off-chain items <em>retrieved</em> from <code>stream</code> (specified by name, ref or creation txid) from local storage and prevents their future automatic retrieval. The <code>items</code> parameter can accept <code>all</code> for all items, a comma-delimited list or array of transaction IDs, an array of <code>{"txid":"id","vout":n}</code> transaction outputs, a <code>{"blocks":blocks-set}</code> set of blocks (where <code>blocks-set</code> takes any format accepted by <code>listblocks</code>) or any query such as <code>{"key":"key1"}</code> accepted by <code>liststreamqueryitems</code>. Returns statistics on how many <code>items</code> were <code>matched</code> and how many <code>chunks</code> were <code>purged</code> and their total <code>size</code>. This <strong>does not purge</strong> items <em>published</em> by this node &ndash; see <code>purgepublisheditems</code>. Note also that if another stream contains an identical item, and neither item is salted, then the purged item may still be available in this stream. To avoid these collisions, create streams with <code>{"salted":true}</code>.</tr>
</tr>
<tr class="api enterprise">
<td><code>retrievestreamitems</code></td>
<td><code>stream<br/>items</td>
<td>Available in <a href="/enterprise/">MultiChain Enterprise</a> only. Queues selected off-chain items in <code>stream</code> (specified by name, ref or creation txid) for retrieval from the network, including items that were not automatically retrieved and items that were explicitly purged. The <code>items</code> parameter takes the same form as for <code>purgestreamitems</code>. Returns statistics on how many <code>items</code> and <code>chunks</code> were <code>matched</code>, and their total <code>size</code>.</tr>
</tr>
<table>
<h5>Managing wallet unspent outputs</h5>
<table>
<tr class="api">
<td><code>combineunspent</code></td>
<td><code>(addresses=*) (minconf=1)<br/>(maxcombines=100) (mininputs=2)<br/>(maxinputs=100) (maxtime=15)</code></td>
<td>Sends transactions to combine unspent outputs (UTXOs) belonging to the same address into a single unspent output, returning a list of txids. This can improve wallet performance, especially for block creators in a chain with short block times and non-zero rewards. Set <code>addresses</code> to a comma-separated list of addresses to combine outputs for, or <code>*</code> for all addresses in the wallet. Only combines outputs with at least <code>minconf</code> confirmations, using between <code>mininputs</code> and <code>maxinputs</code> per transaction. A single call to <code>combineunspent</code> can create up to <code>maxcombines</code> transactions over up to <code>maxtime</code> seconds. See also the <code>autocombine</code> <a href="/developers/runtime-parameters/">runtime parameters</a>.</td>
</tr>
<tr class="api">
<td><code>listlockunspent</code></td>
<td><code></code></td>
<td>Returns a list of locked unspent transaction outputs in the wallet. These will not be used when automatically selecting the outputs to spend in a new transaction.</td>
</tr>
<tr class="api">
<td><code>listunspent</code></td>
<td><code>(minconf=1) (maxconf=999999)<br/>(["address", ...])</code></td>
<td>Returns a list of unspent transaction outputs in the wallet, with between <code>minconf</code> and <code>maxconf</code> confirmations. For a MultiChain blockchain, each transaction output includes <code>assets</code> and <code>permissions</code> fields listing any assets or permission changes encoded within that output. If the third parameter is provided, only outputs which pay an <code>address</code> in this array will be included.</td>
</tr>
<tr class="api">
<td><code>lockunspent</code></td>
<td><code>unlock<br/>([{"txid":"id","vout":n},...])</code></td>
<td>If <code>unlock</code> is <code>false</code>, locks the specified transaction outputs in the wallet, so they will not be used for automatic coin selection. If <code>unlock</code> is <code>true</code>, it unlocks the specified outputs, or unlocks all outputs if no second parameter is provided.</td>
</tr>
</table>
<h5>Working with raw transactions</h5>
<table>
<tr class="api">
<td><code>appendrawchange</code></td>
<td><code>tx-hex address<br/>(native-fee)</code></td>
<td>Adds a change output to the raw transaction in <code>tx-hex</code> given by a previous call to <code>createrawtransaction</code>. Any assets or native currency in the transaction inputs which are not claimed in the outputs will be sent to <code>address</code>, minus the <code>native-fee</code> (which is calculated automatically if omitted). The returned raw transaction can be signed and broadcast to the network using <code>signrawtransaction</code> and <code>sendrawtransaction</code>.</td>
</tr>
<tr class="api">
<td><code>appendrawdata</code></td>
<td><code>tx-hex metadata|object</code></td>
<td>Adds a metadata output to the raw transaction in <code>tx-hex</code> given by a previous call to <code>createrawtransaction</code>. Regular <code>metadata</code> can be specified in <a href="#metadata">one of these forms</a>, or an <code>object</code> can be passed to represent asset issuance, stream creation or a stream item &ndash; see <a href="/developers/raw-transactions/">raw transactions</a> for more details. The returned raw transaction can be signed and broadcast to the network using <code>signrawtransaction</code> and <code>sendrawtransaction</code>.</td>
</tr>
<tr class="api">
<td><code>appendrawtransaction</code></td>
<td><code>tx-hex<br/>[{"txid":"id","vout":n},...]<br/>({"address":amounts,...})</br>(data=[]) (action="")</code></td>
<td>This works like <code>createrawtransaction</code> but adds the given inputs and (regular or metadata) outputs to the raw transaction specified in <code>tx-hex</code>, rather than creating a new transaction. It is particularly useful for accepting an offer of exchange using an address whose private key is held outside the node's wallet. Note that if <code>tx-hex</code> contains more outputs than inputs, the new outputs will be inserted at position <code>n</code>, where <code>n</code> is the number of inputs in <code>tx-hex</code>. (This is important to preserve the viability of certain types of transaction signatures.)</td>
</tr>
<tr class="api">
<td><code>createrawtransaction</code></td>
<td><code>[{"txid":"id","vout":n},...]<br/>{"address":amounts,...}</br>(data=[]) (action="")</code></td>
<td>Creates a transaction spending the specified inputs, sending to the given addresses. Each <code>amounts</code> field can specify a quantity of the native blockchain currency, some asset(s) and/or inline metadata, using <a href="#amounts">one of these forms</a>. The optional <code>data</code> array adds one or more metadata outputs to the transaction, where each element is formatted as passed to <code>appendrawdata</code>. The optional <code>action</code> parameter can be <code>lock</code> (locks the given inputs in the wallet), <code>sign</code> (signs the transaction using wallet keys), <code>lock,sign</code> (does both) or <code>send</code> (signs and sends the transaction). If <code>action</code> is <code>send</code> the txid is returned. If <code>action</code> contains <code>sign</code>, an object with <code>hex</code> and <code>complete</code> fields is returned, as for <code>signrawtransaction</code>. Otherwise, the raw transaction hexadecimal is returned. See <a href="/developers/raw-transactions/">raw transactions</a> for more details on building raw transactions.</td>
</tr>
<tr class="api">
<td><code>createrawsendfrom</code></td>
<td><code>from-address<br/>{"to-address":amounts,...}</br>(data=[]) (action="")</code></td>
<td>This works like <code>createrawtransaction</code>, except it automatically selects the transaction inputs from those belonging to <code>from-address</code>, to cover the appropriate amounts. One or more change outputs going back to <code>from-address</code> will also be added to the end of the transaction.</td>
</tr>
<tr class="api">
<td><code>decoderawtransaction</code></td>
<td><code>tx-hex</code></td>
<td>Returns a JSON object describing the serialized transaction in <code>tx-hex</code>. For a MultiChain blockchain, each transaction output includes <code>assets</code> and <code>permissions</code> fields listing any assets or permission changes encoded within that output. There will also be a <code>data</code> field listing the content of any <code>OP_RETURN</code> outputs in the transaction.</td>
</tr>
<tr class="api">
<td><code>sendrawtransaction</code></td>
<td><code>tx-hex</code></td>
<td>Validates the raw transaction in <code>tx-hex</code> and transmits it to the network, returning the txid. The raw transaction can be created using <code>createrawtransaction</code>, (optionally) <code>appendrawdata</code> and <code>signrawtransaction</code>, or else <code>createrawexchange</code> and <code>appendrawexchange</code>.</td>
</tr>
<tr class="api">
<td><code>signrawtransaction</code></td>
<td><code>tx-hex<br/>([{parent-output},...])<br/>(["private-key",...])<br/>(sighashtype=ALL)</code></td>
<td>Signs the raw transaction in <code>tx-hex</code>, often provided by a previous call to <code>createrawtransaction</code> or <code>createrawsendfrom</code>. Returns a raw hexadecimal transaction in the <code>hex</code> field alongside a <code>complete</code> field stating whether it is now completely signed. If complete, the transaction can be broadcast to the network using <code>sendrawtransaction</code>. If not, it can be passed to other parties for additional signing. To create chains of unbroadcast transactions, pass an optional array of <code>{parent-output}</code> objects, each of which takes the form <code>{"txid":"id","vout":n,"scriptPubKey":"hex"}</code>. To sign using (only) specific private keys, which need not be in the node's wallet, pass an array of <code>"private-key"</code> strings, formatted like the output of <code>dumpprivkey</code>. To sign using the wallet's private keys, omit this parameter or pass <code>null</code>. To sign only part of the transaction, use <code>sighashtype</code> to control the <a href="https://bitcoin.org/en/developer-guide#signature-hash-types">signature hash type</a>.</td>
</tr>
</table>
<h5>Peer-to-peer connections</h5>
<table>
<tr class="api">
<td><code>addnode</code></td>
<td><code>ip(:port)<br/>command</code></td>
<td>Manually adds or removes a peer-to-peer connection (peers are also discovered and added automatically). The <code>ip</code> can be a hostname, IPv4 address, IPv4-as-IPv6 address or IPv6 address. For the entire <code>ip:port</code> you can also use the part after the <code>@</code> symbol of the other node's <code>nodeaddress</code>, as given by the <code>getinfo</code> command. The <code>command</code> parameter should be one of <code>add</code> (to manually queue a node for the next available slot), <code>remove</code> (to remove a node), or <code>onetry</code> (to immediately connect to a node even if a slot is not available).</td>
</tr>
<tr class="api">
<td><code>getaddednodeinfo</code></td>
<td><code>verbose (ip(:port))</code></td>
<td>If <code>verbose=true</code>, returns information about a node which was added using <code>addnode</code>, or all such nodes if <code>ip(:port)</code> is omitted. If <code>verbose=false</code>, returns a list of added nodes only.</td>
</tr>
<tr class="api">
<td><code>getnetworkinfo</code></td>
<td><code></code></td>
<td>Returns information about the network ports to which the node is connected, and its local IP addresses.</td>
</tr>
<tr class="api">
<td><code>getpeerinfo</code></td>
<td><code></code></td>
<td>Returns information about the other nodes to which this node is connected. If this is a MultiChain blockchain, includes <code>handshake</code> and <code>handshakelocal</code> fields showing the remote and local address used during the handshaking for that connection.</td>
</tr>
<tr class="api">
<td><code>ping</code></td>
<td><code></code></td>
<td>Sends a ping message to all connected nodes to measure network latency and backlog. The results are received asynchronously and retrieved from the <code>pingtime</code> field of the response to <code>getpeerinfo</code>.</td>
</tr>
</table>
<h5>Messaging signing and verification</h5>
<table>
<tr class="api">
<td><code>signmessage</code></td>
<td><code>address|privkey<br/>message</code></td>
<td>Returns a base64-encoded digital signature which proves that <code>message</code> was approved by the owner of <code>address</code> (which must belong to this wallet) or any other private key given in <code>privkey</code>. The signature can be verified by any node using the <code>verifymessage</code> command.</td>
</tr>
<tr class="api">
<td><code>verifymessage</code></td>
<td><code>address signature<br/>message</code></td>
<td>Verifies that <code>message</code> was approved by the owner of <code>address</code> by checking the base64-encoded digital <code>signature</code> provided by a previous call to <code>signmessage</code>. The result is <code>true</code> or <code>false</code> unless an error occurred.</td>
</tr>
</table>
<h5>Querying the blockchain</h5>
<table>
<tr class="api">
<td><code>getblock</code></td>
<td><code>hash|height<br/>(verbose=1)</code></td>
<td>Returns information about the block with <code>hash</code> (retrievable from <code>getblockhash</code>) or at the given <code>height</code> in the active chain. Set <code>verbose</code> to <code>0</code> or <code>false</code> for the block in raw hexadecimal form. Set to <code>1</code> or <code>true</code> for a block summary including the <code>miner</code> address and a list of txids. Set to <code>2</code> to <code>3</code> to include more information about each transaction and its raw hexadecimal. Set to <code>4</code> to include a full description of each transaction, formatted like the output of <code>decoderawtransaction</code>.</td>
</tr>
<tr class="api">
<td><code>getblockchaininfo</code></td>
<td><code></code></td>
<td>Returns information about the blockchain, including the <code>bestblockhash</code> of the most recent block on the active chain, which can be compared across nodes to check if they are perfectly synchronized.</td>
</tr>
<tr class="api">
<td><code>getblockhash</code></td>
<td><code>height</code></td>
<td>Returns the hash of the block at the given <code>height</code>. This can be passed to <code>getblock</code> to get information about the block.</td>
</tr>
<tr class="api">
<td><code>getlastblockinfo</code></td>
<td><code>(skip=0)</code></td>
<td>Returns information about the last or recent blocks in the active chain. Omit <code>skip</code> or set to <code>0</code> for information about the most recent block. Pass <code>1</code> for the block before that, and so on. This command can also be used as a <a href="/developers/smart-filters/">Smart Filter callback</a> and provides less information than <code>listblocks</code> or <code>getblock</code>.</td>
</tr>
<tr class="api">
<td><code>getmempoolinfo</code></td>
<td><code></code></td>
<td>Returns information about the memory pool, which contains transactions that the node has seen and validated, but which have not yet been confirmed on the active chain. If the memory pool is growing continuously, this suggests that transactions are being generated faster than the network is able to process them.</td>
</tr>
<tr class="api">
<td><code>getrawmempool</code></td>
<td><code></code></td>
<td>Returns a list of transaction IDs which are in the node's memory pool (see <code>getmempoolinfo</code>).</td>
</tr>
<tr class="api">
<td><code>getrawtransaction</code></td>
<td><code>txid (verbose=0)</code></td>
<td>If <code>verbose</code> is <code>1</code>, returns a JSON object describing transaction <code>txid</code>. This may fail with an error for some transactions if the <a href="/developers/runtime-parameters/">runtime parameter</a> <code>txindex=0</code>. For a MultiChain blockchain, each transaction output includes <code>assets</code> and <code>permissions</code> fields listing any assets or permission changes encoded within that output. There will also be a <code>data</code> field listing the content of any <code>OP_RETURN</code> outputs in the transaction.</td>
</tr>
<tr class="api">
<td><code>gettxout</code></td>
<td><code>txid vout<br/>(unconfirmed=false)</code></td>
<td>Returns details about an unspent transaction output <code>vout</code> of <code>txid</code>. For a MultiChain blockchain, includes <code>assets</code> and <code>permissions</code> fields listing any assets or permission changes encoded within the output. Set <code>unconfirmed</code> to true to include unconfirmed transaction outputs. </td>
</tr>
<tr class="api">
<td><code>listblocks</code></td>
<td><code>blocks<br/>(verbose=false)</code></td>
<td>Returns information about the blocks specified, on the active chain only. The <code>blocks</code> parameter can contain a comma-delimited list or array of block heights, hashes, height ranges (e.g. <code>100-200</code>) or <code>-n</code> for the most recent <code>n</code> blocks. Alternatively, pass an object <code>{"starttime":...,"endtime":...}</code> for blocks whose timestamps are in the given range.</td>
</tr>
</table>
<h5>Binary cache</h5>
<table>
<tr class="api">
<td><code>createbinarycache</code></td>
<td><code></code></td>
<td>This creates a new empty item in the binary cache. The binary cache allows large pieces of data (as raw metadata or in stream items) to be written and read from a chain, while avoiding huge JSON-RPC API requests. Returns a unique textual identifier for the item.</td>
</tr>
<tr class="api">
<td><code>appendbinarycache</code></td>
<td><code>identifier<br/>data-hex</code></td>
<td>Appends the hexadecimal data in <code>data-hex</code> to the binary cache item named <code>identifier</code>, and returns its resulting size. Pass the empty string in <code>data-hex</code> to obtain the item's current size. Each binary cache item is stored as a file in the <code>cache</code> subdirectory of the blockchain directory, and can be safely modified on disk directly by external processes.</td>
</tr>
<tr class="api">
<td><code>deletebinarycache</code></td>
<td><code>identifier</code></td>
<td>Removes the item named <code>identifier</code> from the binary cache.</td>
</tr>
<tr class="api">
<td><code>txouttobinarycache</code></td>
<td><code>identifier<br/>txid vout<br/>(count-bytes=INT_MAX)<br/>(start-byte=0)</code></td>
<td>Extracts the binary data embedded or referenced (for off-chain stream items) in output <code>vout</code> of transaction <code>txid</code> to the binary cache item named <code>identifier</code>, and returns its resulting size. The binary cache item must currently be empty. Use the <code>count-bytes</code> and <code>start-byte</code> parameters to retrieve only part of the data.</td>
</tr>
</table>
<h5>Advanced wallet control</h5>
<table>
<tr class="api">
<td><code>backupwallet</code></td>
<td><code>filename</code></td>
<td>Creates a backup of the <code>wallet.dat</code> file in which the node's private keys and watch-only addresses are stored. The backup is created in file <code>filename</code>. <strong>Use with caution</strong> &ndash; any node with access to this file can perform any action restricted to this node's addresses.</td>
</tr>
<tr class="api">
<td><code>dumpprivkey</code></td>
<td><code>address</code></td>
<td>Returns the private key associated with <code>address</code> in this node's wallet. <strong>Use with caution</strong> &ndash; any node with access to this private key can perform any action restricted to the address.</td>
</tr>
<tr class="api">
<td><code>dumpwallet</code></td>
<td><code>filename</code></td>
<td>Dumps the entire set of private keys in the wallet into a human-readable text format in file <code>filename</code>. <strong>Use with caution</strong> &ndash; any node with access to this file can perform any action restricted to this node's addresses.</td>
</tr>
<tr class="api">
<td><code>encryptwallet</code></td>
<td><code>passphrase</code></td>
<td>This encrypts the node's wallet for the first time, using <code>passphrase</code> as the password for unlocking. Once encryption is complete, the wallet's private keys can no longer be retrieved directly from the <code>wallet.dat</code> file on disk, and MultiChain will stop and need to be restarted. <strong>Use with caution</strong> &ndash; once a wallet has been encrypted it cannot be permanently unencrypted, and must be unlocked for signing transactions with the <code>walletpassphrase</code> command. In a permissioned blockchain, MultiChain will also require the wallet to be unlocked before it can connect to other nodes, or sign blocks that it has created.</td>
</tr>
<tr class="api">
<td><code>getwalletinfo</code></td>
<td><code></code></td>
<td>Returns information about the node's wallet, including <code>txcount</code> showing the number of transactions and stream keys (name preserved for compatibility) and <code>utxocount</code> showing the number of tracked unspent transaction outputs. If the wallet has been encrypted and unlocked, it also shows when it is <code>unlocked_until</code>.</td>
</tr>
<tr class="api">
<td><code>importprivkey</code></td>
<td><code>privkey(s) (label)<br/>(rescan=true)</code></td>
<td>Adds a <code>privkey</code> private key (or an array thereof) to the wallet, together with its associated public address. The <code>rescan</code> parameter controls whether and how the blockchain is rescanned for transactions relating to all wallet addresses, including these new ones. Pass <code>true</code> to rescan the entire chain, <code>false</code> to skip rescanning, and from version 1.0.5, a positive integer to rescan from that block number or a negative integer to rescan that many recent blocks. Returns <code>null</code> if successful.</td>
</tr>
<tr class="api">
<td><code>importwallet</code></td>
<td><code>filename<br/>(rescan=0)</code></td>
<td>Imports the entire set of private keys which were previously dumped (using <code>dumpwallet</code>) into file <code>filename</code> into the wallet, together with their associated public addresses. From version 1.0.5, the <code>rescan</code> parameter controls whether and how the blockchain is rescanned for transactions relating to all wallet addresses, including these new ones. Pass zero or a positive integer to rescan from that block number or a negative integer to rescan that many recent blocks. Versions prior to 1.0.5 always perform a full rescan.</td>
</tr>
<tr class="api">
<td><code>walletlock</code></td>
<td><code></code></td>
<td>This immediately relocks the node's wallet, independent of the timeout provided by a previous call to <code>walletpassphrase</code>.</td>
</tr>
<tr class="api">
<td><code>walletpassphrase</code></td>
<td><code>passphrase timeout</code></td>
<td>This uses <code>passphrase</code> (as set in earlier calls to <code>encryptwallet</code> or <code>walletpassphrasechange</code>) to unlock the node's wallet for signing transactions for the next <code>timeout</code> seconds. In a permissioned blockchain, this will also need to be called before the node can connect to other nodes or sign blocks that it has created.</td>
</tr>
<tr class="api">
<td><code>walletpassphrasechange</code></td>
<td><code>old-passphrase<br/>new-passphrase</code></td>
<td>This changes the wallet's password from <code>old-passphrase</code> to <code>new-passphrase</code>.</td>
</tr>
</table>
<h5>Smart filters and upgrades</h5>
<table>
<tr class="api">
<td><code>approvefrom</code></td>
<td><code>from-address<br/>entity approve</code></td>
<td>Approves or disapproves the specified upgrade or filter from <code>from-address</code>. The <code>entity</code> specifies an upgrade using its name or creation txid, or a filter using its name, ref or creation txid. When approving or disapproving an upgrade or global transaction filter, pass <code>true</code> or <code>false</code> in the <code>approve</code> parameter as appropriate. When approving or disapproving a stream filter for a stream, pass a <code>{"for":stream,"approve":true|false}</code> object instead, where <code>stream</code> is the stream's name, ref or creation txid. Returns the txid of the approval transaction sent.
     </td>
</tr>
<tr class="api">
<td><code>create</code></td>
<td><code>type=streamfilter<br/>name<br/>restrictions<br/>js-code</code></td>
<td>Creates a new stream filter on the blockchain called <code>name</code>. Pass the value <code>"streamfilter"</code> in the <code>type</code> parameter (the <code>create</code> API can also be used to create other things) and the empty object <code>{}</code> in the <code>restrictions</code> parameter. (Stream filters are not created for specific streams, but are rather approved on a per-stream basis by each stream's administrator.) Pass the JavaScript code for the filter itself in <code>js-code</code> &ndash; see <a href="/developers/smart-filters/">Smart Filters</a> for more details. Note that an address requires <code>create</code> permissions to create a stream filter. Returns the txid of the transaction creating the filter.</td>
</tr>
<tr class="api">
<td><code>create</code></td>
<td><code>type=txfilter<br/>name<br/>restrictions<br/>js-code</code></td>
<td>Creates a new (as yet unapproved) transaction filter on the blockchain called <code>name</code>. Pass the value <code>"txfilter"</code> in the <code>type</code> parameter (the <code>create</code> API can also be used to create other things). To apply the filter for all transactions, pass <code>{}</code> in the <code>restrictions</code> parameter. To only apply for transactions referencing a particular asset or stream, pass <code>{"for":"entity"}</code>, where <code>entity</code> is an asset or stream name, ref or creation txid. To apply for multiple entities, pass <code>{"for":["entity1","entity2",...]}</code>. Pass the JavaScript code for the filter itself in <code>js-code</code> &ndash; see <a href="/developers/smart-filters/">Smart Filters</a> for more details. Note that an address requires both <code>admin</code> and <code>create</code> permissions to create a transaction filter. Returns the txid of the transaction creating the filter.</td>
</tr>
<tr class="api">
<td><code>create</code></td>
<td><code>type=upgrade<br/>name open=false<br/>params</code></td>
<td>Creates a new (as yet unapproved) upgrade on the blockchain called <code>name</code>. Pass the value <code>"upgrade"</code> in the <code>type</code> parameter (the <code>create</code> API can also be used to create streams and filters) and <code>false</code> for the <code>open</code> parameter. Pass an object in <code>params</code> with the <a href="/developers/blockchain-parameters">blockchain parameters</a> to change, e.g. <code>{"protocol-version":20005,"target-block-time":20}</code>. As of the most recent protocol version, the following parameters can be upgraded: <code style="white-space:normal;">protocol-version target-block-time maximum-block-size maximum-chunk-size maximum-chunk-count</code>, all <code>max-std-*</code> and all <code>anyone-can-*</code> except <code>mine</code> and <code>admin</code>. To prevent abrupt changes in blockchain capacity and performance, <code>target-block-time</code> cannot be changed more than once per 100 blocks and all capacity-related parameters cannot be changed to less than half or more than double their previous size. To create an upgrade that is applied from a specific block height, include <code>"startblock":12345</code> in the <code>params</code> object. Note that an address requires both <code>admin</code> and <code>create</code> permissions to create an upgrade. Returns the txid of the transaction creating the upgrade.</td>
</tr>
<tr class="api">
<td><code>createfrom</code></td>
<td><code>from-address type<br/>name open=false<br/>{"protocol-version":100xx}</code></td>
<td>This works like <code>create</code>, but with control over the <code>from-address</code> used to create the filter or upgrade. It is useful if the node has multiple addresses with the appropriate permissions.</td>
</tr>
<tr class="api">
<td><code>getfiltercode</code></td>
<td><code>filter</code></td>
<td>Returns the JavaScript code for a transaction or stream filter, where <code>filter</code> is the filter name, ref or creation txid.</td>
</tr>
<tr class="api">
<td><code>liststreamfilters</code></td>
<td><code>(filters=*)<br/>(verbose=false)</code></td>
<td>Returns information about stream filters on the blockchain. Pass a filter name, ref or creation txid in <code>filters</code> to retrieve information about one filter only, an array thereof for multiple filters, or <code>*</code> for all stream filters. The response includes information on whether each filter can be <code>compiled</code> successfully. Set <code>verbose</code> to <code>true</code> to see each filter's <code>creators</code>.</td>
</tr>
<tr class="api">
<td><code>listtxfilters</code></td>
<td><code>(filters=*)<br/>(verbose=false)</code></td>
<td>Returns information about transaction filters on the blockchain, whether pending or approved. Pass a filter name, ref or creation txid in <code>filters</code> to retrieve information about one filter only, an array thereof for multiple filters, or <code>*</code> for all transaction filters. The response includes information on whether each filter can be <code>compiled</code> successfully and whether it has been <code>approved</code> by consensus. Set <code>verbose</code> to <code>true</code> to see each filter's <code>creators</code>, which <code>admins</code> have approved it so far, and <code>pending</code> approval changes.</td>
</tr>
<tr class="api">
<td><code>listupgrades</code></td>
<td><code>(upgrades=*)</code></td>
<td>Returns information about upgrades on the blockchain, whether pending or approved. Pass an upgrade name or creation txid in <code>upgrades</code> to retrieve information about one upgrade only, an array thereof for multiple upgrades, or <code>*</code> for all upgrades. The response includes information on whether each upgrade has been <code>approved</code> by consensus, which <code>admins</code> have approved it so far, how many more admins are <code>required</code> to reach consensus, and the <code>appliedblock</code> where the upgrade became active.</td>
</tr>
<tr class="api">
<td><code>runstreamfilter</code></td>
<td><code>filter<br/>(tx-hex|txid)<br/>(vout)</code></td>
<td>This works like <code>teststreamfilter</code>, but tests a stream filter already created on the blockchain, where <code>filter</code> is the filter name, ref or creation txid.</td>
</tr>
<tr class="api">
<td><code>runtxfilter</code></td>
<td><code>filter<br/>(tx-hex|txid)</code></td>
<td>This works like <code>testtxfilter</code>, but tests a transaction filter already created on the blockchain, where <code>filter</code> is the filter name, ref or creation txid.</td>
</tr>
<tr class="api">
<td><code>teststreamfilter</code></td>
<td><code>restrictions<br/>js-code<br/>(tx-hex|txid)<br/>(vout)</code></td>
<td>Tests a stream filter before it is created on the blockchain. See <code>create streamfilter</code> for a description of the <code>restrictions</code> and <code>js-code</code> parameters. If no <code>tx-hex</code> or <code>txid</code> is passed, only compilation is tested, with <code>compiled</code> in the response indicating success, and <code>reason</code> containing the error if compilation failed. If a raw transaction or the id of a previous transaction containing a stream item is passed in <code>tx-hex|txid</code>, the stream item is also tested against the compiled filter. (If the transaction contains multiple stream items, pass the appropriate output index in <code>vout</code>.) In the response, <code>passed</code> indicates whether the item passed the filter, and <code>reason</code> contains the reason (given by the filter) if not. The response also contains a log of <code>callbacks</code> made by the filter, including their responses, and the <code>time</code> it took to run.</td>
</tr>
<tr class="api">
<td><code>testtxfilter</code></td>
<td><code>restrictions<br/>js-code<br/>(tx-hex|txid)</code></td>
<td>Tests a transaction filter before it is created on the blockchain. See <code>create txfilter</code> for a description of the <code>restrictions</code> and <code>js-code</code> parameters. If no <code>tx-hex</code> or <code>txid</code> is passed, only compilation is tested, with <code>compiled</code> in the response indicating success, and <code>reason</code> containing the error if compilation failed. If a raw transaction or the id of a previous transaction is passed in <code>tx-hex|txid</code>, the transaction is also tested against the compiled filter. In the response, <code>passed</code> indicates whether the transaction passed the filter, and <code>reason</code> contains the reason (given by the filter) if not. The response also contains a log of <code>callbacks</code> made by the filter, including their responses, and the <code>time</code> it took to run.</td>
</tr>
</table>
<h5>Advanced node control</h5>
<table>
<tr class="api">
<td><code>clearmempool</code></td>
<td><code></code></td>
<td>Removes all unconfirmed transactions from this node's memory pool. This can only be called after <code>pause incoming,mining</code>. Successful if no error is returned.</td>
</tr>
<tr class="api">
<td><code>getchunkqueueinfo</code></td>
<td><code></code></td>
<td>Returns information about the queue for retrieving off-chain stream items, providing both a count of <code>chunks</code> and the total number of <code>bytes</code> represented by each state. Chunks can be <code>waiting</code> in the queue, <code>querying</code> across the network, or <code>retrieving</code> from a specific node.</td>
</tr>
<tr class="api">
<td><code>getchunkqueuetotals</code></td>
<td><code></code></td>
<td>Returns cumulative statistics on queries and requests for off-chain stream items sent out by this node, and their outcomes. The API provides both a count of <code>chunks</code> and the total number of <code>bytes</code> represented by each outcome. Of the <code>queries</code> sent out to find a chunk in the network, it shows how many were successfully <code>responded</code> and how many were <code>unresponded</code> (no positive response before timeout). Of the <code>requests</code> for delivery sent to specific nodes, it shows how many were successfully <code>delivered</code>, and how many were <code>undelivered</code> (no delivery before timeout) or <code>baddelivered</code> (mismatching data delivered).</td>
</tr>
<tr class="api">
<td><code>pause</code></td>
<td><code>tasks</code></td>
<td>Pauses the specified <code>tasks</code>, specified as a comma-delimited list of <code>mining</code> (generating blocks), <code>incoming</code> (processing of incoming blocks and transactions) and/or <code>offchain</code> (requesting, relaying or delivering off-chain stream items). Successful if no error is returned.</td>
</tr>
<tr class="api">
<td><code>resume</code></td>
<td><code>tasks</code></td>
<td>Resumes the specified <code>tasks</code>, specified as in the <code>pause</code> command. Successful if no error is returned.</td>
</tr>
<tr class="api">
<td><code>setlastblock</code></td>
<td><code>hash|height</code></td>
<td>Rewinds this node's active chain to <code>height</code> or rewinds/switches to another block with <code>hash</code>. This can only be called after <code>pause incoming,mining</code>. Returns the hash of the last block in the chain after the change.</td>
</tr>
</table>
</div>
<div class="alphabetical" style="display:none;">
<h4>Alphabetical list of API commands &ndash; <a href="#" id="click-by-category">view by category</a></h4>
<p>All optional parameters below are denoted in <code>(round brackets)</code> with non-empty default values indicated after the <code>=</code> symbol. Any commands, parameters and functionality which require <a href="/enterprise/">MultiChain Enterprise</a> are <span class="enterprise">highlighted like this</span>. See also the list of <a href="/developers/api-errors/">error codes and messages</a>.</p>
<table>
<tbody id="alphabetical-apis">
<tr>
<td><strong>Command</strong></td>
<td><strong>Parameters</strong></td>
<td><strong>Description</strong></td>
</tr>
</tbody>
</table>
</div>
<h4 id="amounts">Amounts parameter forms</h4>
<p>All <code>amounts</code> parameters specify the content of a single transaction output and can take any of the following forms:</p>
<ul>
<li>A quantity of the native blockchain currency only, e.g. <code>0.01</code></li>
<li>A single asset quantity, e.g. <code>{"asset1":50}</code></li>
<li>Multiple asset quantities, e.g. <code>{"asset1":50,"asset2":1.5}</code></li>
<li>Asset(s) with native currency specified with a <code>""</code>, e.g. <code>{"asset1":50,"asset2":1.5,"":0.01}</code></li>
<li>Asset(s) and/or native currency with binary inline metadata, e.g. <code>{"asset1":50,"data":"a1b2c3d4"}</code></li>
<li>Asset(s) and/or native currency with textual inline metadata, e.g. <code>{"asset1":50,"asset2":1.5,"data":{"text":"hello"}}</code></li>
<li>Asset(s) and/or native currency with JSON inline metadata, e.g. <code>{"":0.01,"asset1":50,"data":{"json":[1,2,3]}}</code></li>
</ul>
<p>Within these forms, assets can be specified using their name, ref or issuance txid. Note that inline metadata sits within a regular transaction output that can contain spendable assets. This is different from regular transaction metadata or stream items which sit in a separate output that cannot be spent.</p>
<h4 id="metadata">Metadata parameter forms</h4>
<p>All <code>metadata</code> parameters can take any of the following forms:</p>
<ul>
<li>Raw binary metadata in hexadecimal, e.g. <code>a1b2c3d4</code></li>
<li>Raw metadata from the binary cache, e.g. <code>{"cache":"Ev1HQV1aUCY"}</code></li>
<li>Raw textual metadata, e.g. <code>{"text":"hello world"}</code></li>
<li>Raw JSON metadata, e.g. <code>{"json":{"i":[1,2],"j":"yes"}}</code></li>
<li>A binary stream item in hexadecimal, e.g. <code>{"for":"stream1","keys":["key1","key2"],"data":"a1b2c3d4"}</code></li>
<li>A binary stream item from the cache, e.g. <code>{"for":"stream1","keys":["key1","key2"],"data"{"cache":"Ev1HQV1aUCY"}}</code></li>
<li>A textual stream item, e.g. <code>{"for":"stream1","keys":["key1","key2"],"data":{"text":"hello"}}</code></li>
<li>A JSON stream item, e.g. <code>{"for":"stream1","keys":["key1"],"data":{"json":{"i":[1,2]}}}</code></li>
</ul>
<p>In all stream item forms, a single key can be passed using <code>"key":"key1"</code> instead of <code>"keys":["key1","key2"]</code>. In addition, all stream item forms can include an optional <code>"options":"offchain"</code> field to publish their data off-chain.</p>
<h4 id="incompatible">Incompatible changes from MultiChain 1.0</h4>
<p>The MultiChain 2.0 API is close to 100% backwards compatible with applications built on MultiChain 1.0.x. Nonetheless, some enhancements cause inevitable changes, and a major release is a good time to deprecate unclear input formats and shorten responses that were too verbose.</p>
<p>Below is a full list of incompatible changes introduced in the transition from MultiChain 1.0 to 2.0. To continue including all MultiChain 1.0 fields to remain in 2.0 API responses, set the runtime parameter <code>v1apicompatible=1</code>.</p>
<ul>
<li>When viewing stream items, <code>key</code> is replaced by <code>keys</code> showing an array of item keys. (If <code>v1apicompatible=1</code> then <code>key</code> still shows the first key.) Note that when <em>specifying</em> stream items in various APIs, a single key or array can still be used, and <code>key</code> and <code>keys</code> can be used interchangeably.</li>
<li>When listing streams, or viewing a transaction which created a stream, the <code>open</code> field is superceded by the <code>write</code> field of the <code>restrict</code> subelement (with the boolean opposite value).</li>
<li>When viewing a wallet transaction, the payload of stream items is not duplicated in the top-level <code>data</code> element.</li>
<li>When decoding a raw transaction, empty <code>assets</code>, <code>permissions</code> and <code>items</code> arrays for individual outputs are not shown.</li>
<li>When decoding a raw transaction, the payload of raw metadata or stream items is not duplicated in a top-level <code>data</code> element.</li>
<li>When using raw transactions to issue an asset, <code>"create":"asset"</code> must be stated in the data element.</li>
<li>When using raw transactions to perform a follow-on asset issuance, <code>"update":[asset-identifier]</code> must be stated in the data element.</li>
</ul>
<h4 id="accounts">A note about accounts</h4>
<p>MultiChain supports all commands in the Bitcoin Core API (as of version 0.10), except those which relate to external mining hardware and Bitcoin Core's "accounts" mechanism. In Bitcoin Core's "accounts", each address can belong to specific account, which is credited when bitcoin is sent to that address. However the separation of accounts is not preserved when bitcoin is sent out, because the internal accounting mechanism has no relationship to the bitcoin protocol itself. Because of all the confusion this has caused, Bitcoin Core's accounts mechanism is to be <a href="https://github.com/bitcoin/bitcoin/pull/5575">deprecated in future</a>. </p>
<p>MultiChain does not support Bitcoin Core's account APIs, if you are using the new wallet version which is activated by default (<code>walletdbversion=2</code> in the output from <code>getinfo</code>). This includes the commands: <code style="white-space:normal;">getaccount getaccountaddress getreceivedbyaccount listreceivedbyaccount move sendfrom sendmany setaccount</code>. In addition it only supports an empty value for the <code>account</code> parameter of: <code style="white-space:normal;">addmultisigaddress getaddressesbyaccount getbalance getnewaddress</code>. If you are using the old wallet version, MultiChain preserves full backwards compatibility with the Bitcoin Core API, but (a) <code>sendfrom</code> is renamed to <code>sendfromaccount</code>, and (b) the accounts mechanism is not applied to native asset balances, all of which are considered as belonging to a single global account.</p>
<p>Overall we recommend not using accounts at all with MultiChain, and using <code>&quot;&quot;</code> for any <code>account</code> parameter in the API. Instead, to support multiple users in a single MultiChain node's wallet, call <code>getnewaddress</code> to get a different address for each user. You should then use MultiChain's <code>from</code> APIs, such as <code>sendassetfrom</code> and <code>sendfrom</code>, to control whose funds are spent in each transaction. Unlike bitcoin-style accounts, this method maps directly to the blockchain protocol.</p>
<p><script src="/js/api.js" type="text/javascript"></script></p>
					
						</section><!-- end article section -->
						
						<footer>
			
							<p class="clearfix"></p>
							
						</footer> <!-- end article footer -->
					
					</article> <!-- end article -->
					
					
<!-- You can start editing here. -->


			
	<!-- If comments are closed. -->
	<!--<p class="alert alert-info">Comments are closed.</p>-->
				
	


					
						
					
								
				</div> <!-- end #main -->
    
				    
			</div> <!-- end #content -->

		</div> <!-- end #container -->
				
			<footer role="contentinfo" id="outer-footer">
			
				<div id="inner-footer" class="container clearfix">
		          <!--<hr />-->
		          <div id="widget-footer" class="clearfix row">
		            		            		            		            		            		            		          </div>
					
					<nav>
						<div class="footer-links clearfix"><ul id="menu-footer" class="menu"><li id="menu-item-16" class="menu-item menu-item-type-post_type menu-item-object-page menu-item-16"><a href="https://www.multichain.com/about-coin-sciences-ltd/">About Us</a></li>
<li id="menu-item-46" class="menu-item menu-item-type-post_type menu-item-object-page menu-item-46"><a href="https://www.multichain.com/terms-of-service/">Terms</a></li>
<li id="menu-item-51" class="menu-item menu-item-type-post_type menu-item-object-page menu-item-51"><a href="https://www.multichain.com/privacy-policy/">Privacy</a></li>
<li id="menu-item-19" class="menu-item menu-item-type-post_type menu-item-object-page menu-item-19"><a href="https://www.multichain.com/contact-us/">Contact Us</a></li>
<li id="menu-item-27" class="menu-item menu-item-type-post_type menu-item-object-page menu-item-27"><a target="_blank" href="http://twitter.com/CoinSciences">Follow</a></li>
</ul></div>					</nav>
					
					<p class="attribution">MultiChain &copy; 2019 Coin Sciences Ltd<!--MultiChain--></p>
				
					<!--<p class="pull-right"><a href="http://320press.com" id="credit320" title="By the dudes of 320press">320press</a></p>-->
			
				</div> <!-- end #inner-footer -->
				
			</footer> <!-- end footer -->
		
		<!--[if lt IE 7 ]>
  			<script src="//ajax.googleapis.com/ajax/libs/chrome-frame/1.0.3/CFInstall.min.js"></script>
  			<script>window.attachEvent('onload',function(){CFInstall.check({mode:'overlay'})})</script>
		<![endif]-->
		
		<script data-cfasync="false" type="text/javascript">
var addthis_config = {"ui_atversion":300,"data_track_clickback":true,"ignore_server_config":true};
var addthis_share = {};
</script>
                <!-- AddThis Settings Begin -->
                <script data-cfasync="false" type="text/javascript">
                    var addthis_product = "wpp-5.1.2";
                    var wp_product_version = "wpp-5.1.2";
                    var wp_blog_version = "4.2.2";
                    var addthis_plugin_info = {"info_status":"enabled","cms_name":"WordPress","cms_version":"4.2.2","plugin_name":"AddThis Sharing Buttons","plugin_version":"5.1.2","anonymous_profile_id":"wp-7391bf4520c74b4439953444b842f819","select_prefs":{"addthis_per_post_enabled":true,"addthis_above_enabled":false,"addthis_below_enabled":true,"addthis_sidebar_enabled":true,"addthis_above_showon_home":true,"addthis_above_showon_posts":true,"addthis_above_showon_pages":true,"addthis_above_showon_archives":true,"addthis_above_showon_categories":true,"addthis_above_showon_excerpts":true,"addthis_below_showon_home":false,"addthis_below_showon_posts":true,"addthis_below_showon_pages":false,"addthis_below_showon_archives":false,"addthis_below_showon_categories":false,"addthis_below_showon_excerpts":false,"addthis_sidebar_showon_home":false,"addthis_sidebar_showon_posts":true,"addthis_sidebar_showon_pages":false,"addthis_sidebar_showon_archives":false,"addthis_sidebar_showon_categories":false,"sharing_enabled_on_post_via_metabox":true},"page_info":{"template":"pages","post_type":""}};
                    if (typeof(addthis_config) == "undefined") {
                        var addthis_config = {"ui_atversion":300,"data_track_clickback":true,"ignore_server_config":true};
                    }
                    if (typeof(addthis_share) == "undefined") {
                        var addthis_share = {};
                    }
                    if (typeof(addthis_layers) == "undefined") {
                        var addthis_layers = {};
                    }
                </script>
                <script
                    data-cfasync="false"
                    type="text/javascript"
                    src="//s7.addthis.com/js/300/addthis_widget.js#pubid=wp-7391bf4520c74b4439953444b842f819 "
                    async="async"
                >
                </script>
                <script data-cfasync="false" type="text/javascript">
                    (function() {
                        var at_interval = setInterval(function () {
                            if(window.addthis) {
                                clearInterval(at_interval);
                                addthis.layers(addthis_layers);
                            }
                        },1000)
                    }());
                </script>
                <link rel='stylesheet' id='addthis_output-css'  href='https://www.multichain.com/wp-content/plugins/addthis/css/output.css?ver=4.2.2' type='text/css' media='all' />
<script>var pltNewTabURLs = ["http:\/\/twitter.com\/CoinSciences"];(function(){(function(e){var t;t=e.jQueryWP||e.jQuery;return t(function(e){return typeof e.fn.on=="function"?e("body").on("click","a",function(t){var n;n=e(this);if(e.inArray(n.attr("href"),pltNewTabURLs)>-1)return n.attr("target","_blank")}):typeof console!="undefined"&&console!==null?console.log("Page Links To: Some other code has overridden the WordPress copy of jQuery. This is bad. Because of this, Page Links To cannot open links in a new window."):void 0})})(window)}).call(this);</script><!--wp_footer-->
	</body>

</html>

