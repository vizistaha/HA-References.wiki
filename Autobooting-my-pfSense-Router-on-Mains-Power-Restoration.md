# Source & Copyright
[https://brendonmatheson.com/2020/03/22/autobooting-my-pfsense-router-on-mains-power-return.html](https://brendonmatheson.com/2020/03/22/autobooting-my-pfsense-router-on-mains-power-return.html)

<div class="container blog-post" style="padding-bottom: 3em;">
	<div class="row">
		<div class="col-12">
			<h1>Autobooting my pfSense Router on Mains Power Restoration</h1>
			<p style="color: #999999">Home, Bangkok, Thailand, 2020-03-22 07:56 +0700</p>
			<p>
<a href="/tags/infrastructure.html">#infrastructure</a>
<a href="/tags/automation.html">#automation</a>
</p>
			<div class="content">
				<p>The power management situation in my home lab is in pretty good shape now with solid <a href="/2020/02/20/monitoring-apc-ups-units-with-prometheus-on-raspberry-pi.html">monitoring</a> as well as the <a href="https://brendonmatheson.com/2020/03/21/automated-remote-host-shutdown-with-apcupsd.html">auto-shutdown</a> mechanism I implemented yesterday.</p>

<p>There was still an issue whereby if the UPS is fully exhausted and my <a href="https://www.pfsense.org/">pfSense</a> router loses power, it would not automatically reboot when mains power was restored.  By the way my pfSense router is built on this fanless mini-PC:</p>

<p><img src="https://brendonmatheson.com/content/2020/2020-03-22-autobooting-my-pfsense-router-on-mains-power-return/IMG_8024.jpg" alt="" class="img-fluid" /></p>

<p>Since that router is the heart of my network serving VLAN’s, DHCP and routing traffic between my internal networks and to the Internet (via the untrusted vendor-supplied ADSL router) if it is down, the network is down.  In the worst-case if I’m away at the time then I need to get my <a href="https://en.wikipedia.org/wiki/Girlfriend">local support engineer</a> to hit the power button for me.</p>

<p>Fortunately - the fix was very simple.  The BIOS version on my the mini PC that is my pfSense router has an option to boot when power is restored:</p>

<p><img src="https://brendonmatheson.com/content/2020/2020-03-22-autobooting-my-pfsense-router-on-mains-power-return/IMG_7997.jpg" alt="" class="img-fluid" /></p>

<p>Now if power is fully exhausted and everything shuts off, when mains power is restored my pfSense router will boot along with my UniFiUniFi US-24-250W switch and the UniFi nanoHD AP which is powered by the switch via PoE+ - meaning my network infrastructure should all come back online smoothly.</p>
			</div>
		</div>
	</div>





































