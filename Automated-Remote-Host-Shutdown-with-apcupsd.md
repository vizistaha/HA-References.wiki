# Source & Copyright
[https://brendonmatheson.com/2020/03/21/automated-remote-host-shutdown-with-apcupsd.html](https://brendonmatheson.com/2020/03/21/automated-remote-host-shutdown-with-apcupsd.html)
<div class="container blog-post" style="padding-bottom: 3em;">
	<div class="row">
		<div class="col-12">
			<h1>Automated Remote Host Shutdown with apcupsd</h1>
			<p style="color: #999999">Home, Bangkok, Thailand, 2020-03-21 18:02 +0700</p>
			<p>
<a href="/tags/infrastructure.html">#infrastructure</a>
<a href="/tags/automation.html">#automation</a>
</p>
			<div class="content">
				<p>My control node which was already running <code class="highlighter-rouge">apcupsd</code> for <a href="/2020/02/20/monitoring-apc-ups-units-with-prometheus-on-raspberry-pi.html">monitoring purposes</a> is now configured to automatically power off my NAS, backup server and KVM compute node when the remaining charge in the UPS drops to 10 minutes or less.  Here’s how I did it.</p>

<p>This post assumes you already have <code class="highlighter-rouge">apcupsd</code> running - for a guide on setting it up see my <a href="/2020/02/20/monitoring-apc-ups-units-with-prometheus-on-raspberry-pi.html">earlier post</a> on <code class="highlighter-rouge">apcupsd</code> and <code class="highlighter-rouge">apcupsd_exporter</code>.</p>

<h2 id="doshutdown-script">doshutdown Script</h2>

<p>The main script in <code class="highlighter-rouge">/etc/apcupsd</code> is <code class="highlighter-rouge">apccontrol</code> and this script is invoked by the <code class="highlighter-rouge">apcupsd</code> daemon process when it detects power state changes.  You should not actually edit this file directly - however in this script you will see dispatchers for each of the power events that <code class="highlighter-rouge">apcupsd</code> handles:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="k">case</span> <span class="s2">"</span><span class="nv">$1</span><span class="s2">"</span> <span class="k">in
    </span>killpower<span class="p">)</span>
        <span class="nb">echo</span> <span class="s2">"Apccontrol doing: </span><span class="k">${</span><span class="nv">APCUPSD</span><span class="k">}</span><span class="s2"> --killpower on UPS </span><span class="k">${</span><span class="nv">2</span><span class="k">}</span><span class="s2">"</span> | <span class="o">(</span><span class="k">${</span><span class="nv">WALL</span><span class="k">}</span> 2&gt;/dev/null <span class="o">||</span> <span class="nb">cat</span><span class="o">)</span>
        <span class="nb">sleep </span>10
        <span class="k">${</span><span class="nv">APCUPSD</span><span class="k">}</span> <span class="nt">--killpower</span>
        <span class="nb">echo</span> <span class="s2">"Apccontrol has done: </span><span class="k">${</span><span class="nv">APCUPSD</span><span class="k">}</span><span class="s2"> --killpower on UPS </span><span class="k">${</span><span class="nv">2</span><span class="k">}</span><span class="s2">"</span> | <span class="o">(</span><span class="k">${</span><span class="nv">WALL</span><span class="k">}</span> 2&gt;/dev/null <span class="o">||</span> <span class="nb">cat</span><span class="o">)</span>
    <span class="p">;;</span>
    commfailure<span class="p">)</span>
        <span class="nb">echo</span> <span class="s2">"Warning communications lost with UPS </span><span class="k">${</span><span class="nv">2</span><span class="k">}</span><span class="s2">"</span> | <span class="k">${</span><span class="nv">WALL</span><span class="k">}</span>
    <span class="p">;;</span>
    commok<span class="p">)</span>
        <span class="nb">echo</span> <span class="s2">"Communications restored with UPS </span><span class="k">${</span><span class="nv">2</span><span class="k">}</span><span class="s2">"</span> | <span class="k">${</span><span class="nv">WALL</span><span class="k">}</span>
    <span class="p">;;</span>
    
    ...
</code></pre></div></div>

<p>To handle one of these events you just need to create a script with the name of that event in the <code class="highlighter-rouge">/etc/apcupsd</code> directory.  The event we want to handle is <strong>doshutdown</strong> which is triggered when the time threshold or one of the other thresholds configured in <code class="highlighter-rouge">apcupsd.conf</code> is reached.</p>

<p>In my case I just wanted to issue shutdown to the three hosts mentioned above - here is my <code class="highlighter-rouge">doshutdown</code> script:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="nv">$ </span><span class="nb">cat</span> /etc/apcupsd/doshutdown

<span class="c">#!/bin/bash</span>

<span class="nv">WALL</span><span class="o">=</span>wall

<span class="nb">echo</span> <span class="s2">"Shutdown initiated by apcupsd"</span> | <span class="k">${</span><span class="nv">WALL</span><span class="k">}</span>

<span class="nb">echo</span> <span class="s2">"Issuing shutdown command to nas"</span> | <span class="k">${</span><span class="nv">WALL</span><span class="k">}</span>
ssh shutdownbot@nas <span class="s2">"sudo /sbin/shutdown -h now"</span> &amp;

<span class="nb">echo</span> <span class="s2">"Issuing shutdown command to backup"</span> | <span class="k">${</span><span class="nv">WALL</span><span class="k">}</span>
ssh shutdownbot@backup <span class="s2">"sudo /sbin/shutdown -h now"</span> &amp;

<span class="nb">echo</span> <span class="s2">"Issuing shutdown command to kvmcompute"</span> | <span class="k">${</span><span class="nv">WALL</span><span class="k">}</span>
ssh shutdownbot@kvmcompute <span class="s2">"sudo /sbin/shutdown -h now"</span> &amp;
</code></pre></div></div>

<p>See the documentation for a full explanation of <a href="http://www.apcupsd.org/manual/manual.html#customizing-event-handling">customizing event handlers</a>.  Note that the script needs to be executable - ie. <code class="highlighter-rouge">chmod 755 doshutdown</code>.</p>

<p>As you can see from this script we need a user called <code class="highlighter-rouge">shutdownbot</code> on each of the hosts which has sufficient rights to <code class="highlighter-rouge">sudo shutdown</code> with no password.</p>

<h2 id="remaing-minutes-threshold">Remaing Minutes Threshold</h2>

<p>I set the threshold in <code class="highlighter-rouge">/etc/apcupsd/apcupsd.conf</code> to 10 minutes - meaning that when <code class="highlighter-rouge">apcupsd</code> detects that the UPS is down to 10 minutes charge it will trigger the <code class="highlighter-rouge">doshutdown</code> action:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>MINUTES 10
</code></pre></div></div>

<h2 id="key-pair">Key Pair</h2>

<p><code class="highlighter-rouge">apcupsd</code> is running as root on my control node (not totally happy with that but that is a backlog item for another day).  Since the root user will be ssh’ing to each box I created a SSH keypair as root:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="nb">sudo </span>ssh-keygen <span class="nt">-t</span> rsa <span class="nt">-b</span> 2048
</code></pre></div></div>

<p>Then grabbed the public key as this will need to be authorized on each of the target nodes</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="nb">cat</span> /root/.ssh/id_rsa.pub
</code></pre></div></div>

<h2 id="linux-hosts">Linux Hosts</h2>

<p>On my KVM compute node and backup node which both run Linux provisioning the <code class="highlighter-rouge">shutdownbot</code> user followed the same process:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="nb">sudo </span>useradd <span class="nt">-u</span> 2004 <span class="nt">-m</span> <span class="nt">-s</span> /bin/bash shutdownbot
</code></pre></div></div>

<p>I have a little table of user ID’s for these service accounts so that I can keep them consistent across hosts - in this case shutdownbot got the ID 2004.</p>

<p>After creating the user I edited the sudoers file and granted shutdownbot the ability to run the shutdown command:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="nb">sudo </span>visudo
</code></pre></div></div>

<p>The config rule to allow this is:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>shutdownbot ALL=(ALL) NOPASSWD:/sbin/shutdown -h now
</code></pre></div></div>

<p>Importantly we’re only allowing <code class="highlighter-rouge">shutdownbot</code> to run one specific command as <code class="highlighter-rouge">sudo</code>, meaning the blast radius of the account being compromised is limited.  The <code class="highlighter-rouge">NOPASSWD</code> directive is required so that it can be invoked by the apcupsd daemon without human interaction.</p>

<p>Finally we can register the previously created public key as an authorized key for <code class="highlighter-rouge">shutdownbot</code>:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="nb">mkdir</span> /home/shutdownbot/.ssh
<span class="nb">chmod </span>700 /home/shutdownbot/.ssh
<span class="nb">echo</span> &lt;<span class="nb">paste </span>id_rsa.pub contents here&gt; <span class="o">&gt;</span> /home/shutdownbot/.ssh/authorized_keys
<span class="nb">chmod </span>600 /home/shutdownbot/.ssh/authorized_keys
<span class="nb">chown</span> <span class="nt">-R</span> shutdownbot:shutdownbot /home/shutdownbot/.ssh
</code></pre></div></div>

<h2 id="synology-nas">Synology NAS</h2>

<p>On my Synology NAS the process was a bit different.  To create the user I logged into the DSM console and used the Users applet from the Control Panel to create the new <code class="highlighter-rouge">shutdownbot</code> user:</p>

<p><img src="https://brendonmatheson.com/content/2020/2020-03-21-automated-remote-host-shutdown-with-apcupsd/synology_shutdownbot_user_01.png" alt="" class="img-fluid" /></p>

<p>Unfortunately due to a change that was made in DSM around version 6.2.2 it is necessary to make this user a member of the administrators group for it to be able to access SSH.</p>

<p><img src="https://brendonmatheson.com/content/2020/2020-03-21-automated-remote-host-shutdown-with-apcupsd/synology_shutdownbot_user_02.png" alt="" class="img-fluid" /></p>

<p>However you can lock down access further by overriding the permissions and application access to deny everything except access to the homes share:</p>

<p><img src="https://brendonmatheson.com/content/2020/2020-03-21-automated-remote-host-shutdown-with-apcupsd/synology_shutdownbot_user_03.png" alt="" class="img-fluid" /></p>

<p><img src="https://brendonmatheson.com/content/2020/2020-03-21-automated-remote-host-shutdown-with-apcupsd/synology_shutdownbot_user_04.png" alt="" class="img-fluid" /></p>

<p>Next SSH into the NAS as <code class="highlighter-rouge">admin</code> and register the public key:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="nb">mkdir</span> /var/services/homes/shutdownbot/.ssh
<span class="nb">chmod </span>700 /var/services/homes/shutdownbot/.ssh
<span class="nb">echo</span> &lt;<span class="nb">paste </span>id_rsa.pub contents here&gt; <span class="o">&gt;</span> /var/services/homes/shutdownbot/.ssh/authorized_keys
<span class="nb">chmod </span>600 /var/services/homes/shutdownbot/.ssh/authorized_keys
<span class="nb">chown</span> <span class="nt">-R</span> shutdownbot:users /var/services/homes/shutdownbot/.ssh
</code></pre></div></div>

<p>Then also changed the permissions on the user directory - as noted in my earlier post this step is not well documented, but’s necessary for SSH with to work with a keypair:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="nb">chmod </span>700 /var/services/homes/shutdownbot
</code></pre></div></div>

<p>The Synology OS doesn’t include <code class="highlighter-rouge">visudo</code> so you need to directly edit the <code class="highlighter-rouge">sudoers</code> file.</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code>vi /etc/sudoers
</code></pre></div></div>

<p>The advantage of <code class="highlighter-rouge">visudo</code> is that it will validate your changes before applying them - when directly editing you don’t have that validation so be very careful when making your edits so you don’t accidentally lock yourself out of <code class="highlighter-rouge">sudo</code> by committing a bad config.  The line to be added is the same as on the Linux nodes:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code># Allow the shutdownbot user to run shutdown commands
shutdownbot ALL=(ALL) NOPASSWD:/sbin/shutdown -h now
</code></pre></div></div>

<h2 id="testing">Testing</h2>

<p>Back on the control node now check that SSH works:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="nb">sudo </span>ssh shutdownbot@nas
<span class="nb">sudo </span>ssh shutdownbot@compute
<span class="nb">sudo </span>ssh shutdownbot@backup
</code></pre></div></div>

<p>Next test that the <code class="highlighter-rouge">doshutdown</code> script works by directly invoking it - this should shutdown the remote hosts:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code>./doshutdown
</code></pre></div></div>

<p>Finally test the end-to-end integration by pulling the mains power from the UPS and observe it shutdown the remote hosts when the 10 minute remaining charge threshold is reached.</p>

<p>It’s nice to have a Grafana dashboard to monitor the state of your UPS while testing, in particular so you can see the remaining charge and remaining runtime.  For example here’s the Grafana dashboard running on my control node just after pulling mains power showing remaining runtime of 15.6 minutes</p>

<p><img src="https://brendonmatheson.com/content/2020/2020-03-21-automated-remote-host-shutdown-with-apcupsd/IMG_8009.jpg" alt="" class="img-fluid" /></p>

<p>The remaining charge got down to 8 minutes before the script ran to shutdown the nodes - the rate of discharge was a bit faster than apcupsd’s estimate meaning that it overshot the 10 minute threshold before kicking in:</p>

<p><img src="https://brendonmatheson.com/content/2020/2020-03-21-automated-remote-host-shutdown-with-apcupsd/IMG_8017.jpg" alt="" class="img-fluid" /></p>

<p>With the load reduced after auto-shutting down the remote hosts, the UPS had sufficient charge to run the remaining devices (control node, UniFi network switch, pfSense firewall, and UniFi AP) for an estimated 34 minutes (not sure how accurate that is):</p>

<p><img src="https://brendonmatheson.com/content/2020/2020-03-21-automated-remote-host-shutdown-with-apcupsd/IMG_8018.jpg" alt="" class="img-fluid" /></p>

<p>If you want to setup a dashboard like this check out my <a href="https://brendonmatheson.com/2020/02/20/monitoring-apc-ups-units-with-prometheus-on-raspberry-pi.html">earlier post</a> on deploying <code class="highlighter-rouge">apcupsd_exporter</code> with Prometheus and Grafana.</p>

<h2 id="disable-shutdown-of-control-node">Disable Shutdown of control Node</h2>

<p>One final thing - I don’t want the control node itself which is running <code class="highlighter-rouge">apcupsd</code> to be shutdown when the 10 minute threshold is reached because it will eventually have it’s own local battery backup in the form of two 18650 cells which will keep it running for around 12 hours.  The control node needs to stay online until the bitter end so that it can be used to issue wake-on-lan packets to the other nodes when mains power is restored.</p>

<p>As noted at the beginning of this post you should not directly edit the <code class="highlighter-rouge">/etc/apcupsd/apccontrol </code> script because it will be replaced between upgrades (although the apcupsd package hasn’t been updated for years) however the behaviour is to invoke your doshutdown script AND execute the default lines in <code class="highlighter-rouge">apccontrol</code> which are:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code>    doshutdown<span class="o">)</span>
        <span class="nb">echo</span> <span class="s2">"UPS </span><span class="k">${</span><span class="nv">2</span><span class="k">}</span><span class="s2"> initiated Shutdown Sequence"</span> | <span class="k">${</span><span class="nv">WALL</span><span class="k">}</span>
        <span class="c">#${SHUTDOWN} -h now "apcupsd UPS ${2} initiated shutdown"</span>
    <span class="p">;;</span>
</code></pre></div></div>

<p>So I had to go in and comment that shutdown command.</p>

<h2 id="conclusion">Conclusion</h2>

<p>It feels really good to have this mechanism in place to provide some level of assurance that devices in my home lab running sensitive file systems will be shutdown cleanly in case of a power outage.</p>
			</div>
		</div>
	</div>











