Source & Copyright -> [https://brendonmatheson.com/2020/02/20/monitoring-apc-ups-units-with-prometheus-on-raspberry-pi.html](https://brendonmatheson.com/2020/02/20/monitoring-apc-ups-units-with-prometheus-on-raspberry-pi.html)

<div class="container blog-post" style="padding-bottom: 3em;">
	<div class="row">
		<div class="col-12">
			<h1>Monitoring APC UPS Units with Prometheus on Raspberry Pi</h1>
			<p>Home, Bangkok, Thailand, 2020-02-20 22:14 +0700</p>
<div style="position: relative; height: 450px;">
	<div style="height: 450px; width: 100%; background: url('https://brendonmatheson.com/content/2020/2020-02-20-monitoring-apc-ups-units-with-prometheus-on-raspberry-pi/IMG_8051.jpg'); background-position: center; background-repeat: no-repeat; background-attachment: scroll; background-size: cover; ">&nbsp;</div>
	
</div>
			<div class="content">
				<p>I’ve recently implemented Prometheus so I can monitor my new KVM host which replaced my old VMWare ESXi hosts.  It occurred to me that maybe I could monitor my APC UPS units (one on my workstation and one on my server stack) also using Prometheus.</p>

<p>It turns out this is readily achievable using a couple of off-the shelf open-source components:</p>

<ul>
  <li><strong>apcupsd</strong> - a long-standing free software (as in GPL) project which can connect to APC UPS units over USB (and other channels)</li>
  <li><strong><a href="https://github.com/mdlayher/apcupsd_exporter">apcupsd_exporter</a></strong> - a simple exporter that connects to apcupsd and exports the metrics in Prometheus format on an HTTP endpoint</li>
</ul>

<p>It’s pretty straightforward to set this up, but there’s a couple of minor gotcha’s so the following is my write-up of how to do this.</p>

<h2 id="os">OS</h2>

<p>Do a fresh install of Raspbian - my build today was done on <a href="https://www.raspberrypi.org/downloads/raspbian/">Raspbian Buster Lite</a> 2020-02-13.  Nothing special here and there are hundreds of tutorials on this as well as the <a href="https://www.raspberrypi.org/documentation/installation/installing-images/">Raspberry Pi official docs</a>.</p>

<p>After booting up run a quick package upgrade:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="nb">sudo </span>apt-get update <span class="o">&amp;&amp;</span> <span class="nb">sudo </span>apt-get upgrade <span class="nt">-y</span>
</code></pre></div></div>

<h2 id="apcupsd">apcupsd</h2>

<p>apcupsd is available as a Raspbian package so getting it is very simple:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="nb">sudo </span>apt-get <span class="nb">install</span> <span class="nt">-y</span> apcupsd
</code></pre></div></div>

<p>Once installed, edit <code class="highlighter-rouge">/etc/apcupsd/apcupsd.conf</code> to suit your APC UPS model and connectivity type - see the <a href="http://www.apcupsd.org/manual/manual.html#configuration-directive-reference">configuration reference</a> for details.</p>

<p>In my case both my UPS’s are <a href="https://www.apc.com/shop/th/en/products/APC-Back-UPS-1400VA-230V-AVR-Universal-and-IEC-Sockets/P-BX1400U-MS">Back-UPS 1400</a> units which connect via USB and the only thing I needed to change was blanking the DEVICE setting as suggested in the configuration reference:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code>UPSCABLE usb
UPSTYPE usb
DEVICE
LOCKFILE /var/lock
UPSCLASS standalone
UPSMODE disable
</code></pre></div></div>

<p>Create the systemd unit at <code class="highlighter-rouge">/etc/systemd/system/apcupsd.service</code>:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>[Unit]
Description=APC UPS Power Control Daemon for Linux

[Service]
ExecStartPre=-/bin/rm -f /etc/apcupsd/powerfail
ExecStart=/sbin/apcupsd -b -f /etc/apcupsd/apcupsd.conf

[Install]
WantedBy=multi-user.target
</code></pre></div></div>

<p>Start the service:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="nb">sudo </span>systemctl daemon-reload
<span class="nb">sudo </span>systemctl <span class="nb">enable </span>apcupsd
<span class="nb">sudo </span>systemctl start apcupsd
</code></pre></div></div>

<p>Test:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="nb">sudo </span>apcaccess
</code></pre></div></div>

<h2 id="apcupsd_exporter">apcupsd_exporter</h2>

<p>The exporter is written in golang and there’s no official ARM build released for this so we need to build it from source:</p>

<p>Clone the code to your Raspberry Pi:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code>git clone https://github.com/mdlayher/apcupsd_exporter.git
</code></pre></div></div>

<p>Install the golang toolchain</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="nb">sudo </span>apt-get <span class="nb">install </span>golang
</code></pre></div></div>

<p>Note if you don’t want the golang toolchain to be sat on your Pi after installation you can remove the golang tools after the build is complete, or you could build it on another Pi, or even build it inside a Docker container.</p>

<p>Build the project:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code>go build
</code></pre></div></div>

<p>Run the <code class="highlighter-rouge">apcupsd_exporter</code> binary that you’ve just built to check that it works:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code>./apcupsd_exporter
</code></pre></div></div>

<p>With it running, pull metrics via curl (or your web browser):</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code>curl https://localhost:9162/metrics
</code></pre></div></div>

<p>Now let’s setup a systemd unit to run the exporter when the Pi is booted.  Using vi or your preferred text editor:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code>vi /etc/systemd/system/apcupsd_exporter.service
</code></pre></div></div>

<p>Define the unit as follows</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>[Unit]
Description=apcupsd_exporter

[Service]
TimeoutStartSec=0
ExecStart=/usr/local/bin/apcupsd_exporter

[Install]
WantedBy=multi-user.target
</code></pre></div></div>

<p>Now register it to be started on boot and start it:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="nb">sudo </span>systemd daemon-reload
<span class="nb">sudo </span>systemd <span class="nb">enable </span>apcupsd_exporter
<span class="nb">sudo </span>systemd start apcupsd_exporter
</code></pre></div></div>

<p>Then verify again that metrics are being served:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code>curl https://localhost:9162/metrics
</code></pre></div></div>

<h2 id="prometheus-config">Prometheus Config</h2>

<p>Back on your Prometheus server add a new job to prometheus.yml - in this example the Pi running <code class="highlighter-rouge">apcupsd_exporter</code> is at 10.0.0.99:</p>

<div class="language-yaml highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="pi">-</span> <span class="na">job_name</span><span class="pi">:</span> <span class="s2">"</span><span class="s">ups"</span>
  <span class="na">static_configs</span><span class="pi">:</span>
    <span class="pi">-</span> <span class="na">targets</span><span class="pi">:</span> <span class="pi">[</span><span class="s2">"</span><span class="s">10.0.0.99:9162"</span><span class="pi">]</span>
</code></pre></div></div>

<p>Then restart Prometheus to get it to reload the config.  After a few minutes metrics will be available in Prometheus.</p>

<h2 id="dashboard-definition">Dashboard Definition</h2>

<p>Here’s how I defined my UPS dashboard in Grafana to show the metrics for both my APC UPS units.  I created two views - first is a minimal view which works best on the small screen I’m planning to use for my control node project:</p>

<p><img src="https://brendonmatheson.com/content/2020/2020-02-20-monitoring-apc-ups-units-with-prometheus-on-raspberry-pi/rackmon_dashboard_50pc.png" alt="" class="img-fluid" /></p>

<p>The metrics queries are:</p>

<ul>
  <li>Remaining: apcupsd_battery_time_left_seconds{job=”ups”,ups_name=”bkkcontrol01”}</li>
  <li>Charge: apcupsd_battery_charge_percent{job=”ups”,ups_name=”bkkcontrol01”}</li>
</ul>

<p>Also make sure the single-stat panels are set to Instant and show Current value not Average.</p>

<p>And also a detailed dashboard for seeing most of the available metrics - frankly the simple dashboard is more useful:</p>

<p><img src="https://brendonmatheson.com/content/2020/2020-02-20-monitoring-apc-ups-units-with-prometheus-on-raspberry-pi/detailed_dashboard_50pc.png" alt="" class="img-fluid" /></p>

<p>Note my the UPS on my workstation (upsblackhawk) is currently faulty which is why it’s showing only 6 seconds.</p>
			</div>
		</div>
	</div>

	