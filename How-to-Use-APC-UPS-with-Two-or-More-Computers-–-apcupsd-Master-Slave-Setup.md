# Source & Copyright
[https://www.pontikis.net/blog/apc-ups-master-slave-setup-apcupsd](https://www.pontikis.net/blog/apc-ups-master-slave-setup-apcupsd)

<article id="post-918">
<header class="entry-header clr">
	<h1 class="single-post-title entry-title" itemprop="headline">How to Use APC UPS with Two or More Computers – apcupsd Master Slave Setup</h1><!-- .single-post-title -->
</header><!-- .entry-header -->
<ul class="meta ospm-default clr">	
					<li class="meta-author" itemprop="name"><span class="screen-reader-text">Post author:</span><i class=" icon-user" aria-hidden="true" role="img"></i><a href="https://www.pontikis.net/author/pontikis" title="Posts by Christos Pontikis" rel="author" itemprop="author" itemscope="itemscope" itemtype="https://schema.org/Person">Christos Pontikis</a></li>	
					<li class="meta-date" itemprop="datePublished"><span class="screen-reader-text">Post published:</span><i class=" icon-clock" aria-hidden="true" role="img"></i>December 17, 2016</li>
					<li class="meta-cat"><span class="screen-reader-text">Post category:</span><i class=" icon-folder" aria-hidden="true" role="img"></i><a href="https://www.pontikis.net/blog/category/linux-administration" rel="category tag">Linux Administration</a></li>
</ul>
<div class="post-tags clr">
	<span class="owp-tag-text">Tags: </span><a href="https://www.pontikis.net/blog/tag/apc" rel="tag">apc</a><span class="owp-sep">,</span> <a href="https://www.pontikis.net/blog/tag/apcupsd" rel="tag">apcupsd</a><span class="owp-sep">,</span> <a href="https://www.pontikis.net/blog/tag/debian" rel="tag">debian</a><span class="owp-sep">,</span> <a href="https://www.pontikis.net/blog/tag/hardware" rel="tag">hardware</a><span class="owp-sep">,</span> <a href="https://www.pontikis.net/blog/tag/hm" rel="tag">hm</a><span class="owp-sep">,</span> <a href="https://www.pontikis.net/blog/tag/how-to" rel="tag">how-to</a><span class="owp-sep">,</span> <a href="https://www.pontikis.net/blog/tag/sysadmin" rel="tag">sysadmin</a><span class="owp-sep">,</span> <a href="https://www.pontikis.net/blog/tag/t_eg" rel="tag">t_eg</a><span class="owp-sep">,</span> <a href="https://www.pontikis.net/blog/tag/ubuntu" rel="tag">ubuntu</a><span class="owp-sep">,</span> <a href="https://www.pontikis.net/blog/tag/ups" rel="tag">ups</a></div>
<div class="thumbnail">
	<img width="800" height="840" src="https://www.pontikis.net/wp-content/uploads/2016/12/apcupsd-master-slave.jpg" class="attachment-full size-full wp-post-image" alt="You are currently viewing How to Use APC UPS with Two or More Computers – apcupsd Master Slave Setup" itemprop="image" decoding="async" fetchpriority="high" srcset="https://www.pontikis.net/wp-content/uploads/2016/12/apcupsd-master-slave.jpg 800w, https://www.pontikis.net/wp-content/uploads/2016/12/apcupsd-master-slave-286x300.jpg 286w, https://www.pontikis.net/wp-content/uploads/2016/12/apcupsd-master-slave-768x806.jpg 768w" sizes="(max-width: 800px) 100vw, 800px">
</div><!-- .thumbnail -->
<div class="entry-content clr" itemprop="text">
	<div class="lwptoc lwptoc-autoWidth lwptoc-baseItems lwptoc-light lwptoc-notInherit" data-smooth-scroll="1" data-smooth-scroll-offset="24" data-lwptoc-initialized="1"><div class="lwptoc_i">    <div class="lwptoc_header">
        <b class="lwptoc_title">Contents</b>                    <span class="lwptoc_toggle">
                <a href="#" class="lwptoc_toggle_label" data-label="show">hide</a>
            </span>
            </div>
<div class="lwptoc_items lwptoc_items-visible">
    <div class="lwptoc_itemWrap"><div class="lwptoc_item">    <a href="#Installation">
                    <span class="lwptoc_item_number">1</span>
                <span class="lwptoc_item_label">Installation</span>
    </a>
    </div><div class="lwptoc_item">    <a href="#Configuration_ON_MASTER_COMPUTER">
                    <span class="lwptoc_item_number">2</span>
                <span class="lwptoc_item_label">Configuration ON MASTER COMPUTER</span>
    </a>
    <div class="lwptoc_itemWrap"><div class="lwptoc_item">    <a href="#STEP_1_-_Edit_main_configuration_file">
                    <span class="lwptoc_item_number">2.1</span>
                <span class="lwptoc_item_label">STEP 1 – Edit main configuration file</span>
    </a>
    </div><div class="lwptoc_item">    <a href="#STEP_2_-_Edit_etcapcupsdhostsconf">
                    <span class="lwptoc_item_number">2.2</span>
                <span class="lwptoc_item_label">STEP 2 – Edit etc/apcupsd/hosts.conf</span>
    </a>
    </div><div class="lwptoc_item">    <a href="#STEP_3_-_Edit_etcdefaultapcupsd">
                    <span class="lwptoc_item_number">2.3</span>
                <span class="lwptoc_item_label">STEP 3 – Edit /etc/default/apcupsd</span>
    </a>
    </div><div class="lwptoc_item">    <a href="#STEP_4_-_Finally_restart_apcupsd">
                    <span class="lwptoc_item_number">2.4</span>
                <span class="lwptoc_item_label">STEP 4 – Finally, restart apcupsd</span>
    </a>
    </div></div></div><div class="lwptoc_item">    <a href="#Configuration_ON_SLAVE_COMPUTERS">
                    <span class="lwptoc_item_number">3</span>
                <span class="lwptoc_item_label">Configuration ON SLAVE COMPUTER(S)</span>
    </a>
    <div class="lwptoc_itemWrap"><div class="lwptoc_item">    <a href="#STEP_1_-_Edit_main_configuration_file1">
                    <span class="lwptoc_item_number">3.1</span>
                <span class="lwptoc_item_label">STEP 1 – Edit main configuration file</span>
    </a>
    </div><div class="lwptoc_item">    <a href="#STEP_2_-_Edit_etcdefaultapcupsd">
                    <span class="lwptoc_item_number">3.2</span>
                <span class="lwptoc_item_label">STEP 2 – Edit /etc/default/apcupsd</span>
    </a>
    </div><div class="lwptoc_item">    <a href="#STEP_3_-_Finally_restart_apcupsd">
                    <span class="lwptoc_item_number">3.3</span>
                <span class="lwptoc_item_label">STEP 3 – Finally, restart apcupsd</span>
    </a>
    </div></div></div><div class="lwptoc_item">    <a href="#Configuration_synopsis">
                    <span class="lwptoc_item_number">4</span>
                <span class="lwptoc_item_label">Configuration synopsis</span>
    </a>
    </div><div class="lwptoc_item">    <a href="#View_logs">
                    <span class="lwptoc_item_number">5</span>
                <span class="lwptoc_item_label">View logs</span>
    </a>
    </div><div class="lwptoc_item">    <a href="#Command_line_interface">
                    <span class="lwptoc_item_number">6</span>
                <span class="lwptoc_item_label">Command line interface</span>
    </a>
    <div class="lwptoc_itemWrap"><div class="lwptoc_item">    <a href="#Output_in_MASTER_host_name_atlas">
                    <span class="lwptoc_item_number">6.1</span>
                <span class="lwptoc_item_label">Output in MASTER (host name “atlas”)</span>
    </a>
    </div><div class="lwptoc_item">    <a href="#Output_in_SLAVE_host_name_athena">
                    <span class="lwptoc_item_number">6.2</span>
                <span class="lwptoc_item_label">Output in SLAVE (host name “athena”)</span>
    </a>
    </div></div></div><div class="lwptoc_item">    <a href="#Web_interface">
                    <span class="lwptoc_item_number">7</span>
                <span class="lwptoc_item_label">Web interface</span>
    </a>
    </div><div class="lwptoc_item">    <a href="#Graphical_interface_gapcmon">
                    <span class="lwptoc_item_number">8</span>
                <span class="lwptoc_item_label">Graphical interface (gapcmon)</span>
    </a>
    </div><div class="lwptoc_item">    <a href="#Test_your_UPS">
                    <span class="lwptoc_item_number">9</span>
                <span class="lwptoc_item_label">Test your UPS</span>
    </a>
    </div></div></div>
</div></div>


<p>In a <a href="/blog/ups-power-management-ubuntu-16.04">previous
post</a> it was described how to setup and monitor a UPS dedicated
to your Ubuntu workstation computer (<strong>STANDALONE</strong>
mode).</p>



<p>There is also <a href="/blog/apc-ups-on-ubuntu-workstation">another post</a> about the
use of <a href="http://www.apcupsd.com/" target="_blank" rel="nofollow noopener noreferrer">apcupsd</a>, an Open Source solution to monitor your
<a href="http://www.apc.com" target="_blank" rel="nofollow noopener noreferrer">APC</a>
UPS, which is connected to your Ubuntu workstation computer
(<strong>STANDALONE</strong> mode).</p>



<p>In some cases you want your UPS to protect more than one
computer (<strong>MASTER-SLAVE</strong> mode). <a href="http://www.apcupsd.com/" target="_blank" rel="nofollow noopener noreferrer">apcupsd</a> is a great solution in case of APC UPS. In
my case, I use an <a href="http://www.apc.com" target="_blank" rel="nofollow noopener noreferrer">APC</a> UPS (“APC Back UPS BR1500GI RS 1500VA (LI)”)
which is physically connected via USB with an Ubuntu file and
backup server (host name <var>atlas</var>, IP 192.168.1.52 – the
<strong>MASTER</strong> computer). But I also want my UPS to
protect my Ubuntu workstation (host name <var>athena</var>, IP
192.168.1.51 – the <strong>SLAVE</strong> computer).</p>



<p>It is <strong>very important the network switch to be powered by
the UPS</strong> (so the <a href="http://www.apcupsd.org/manual/manual.html#nis-server-client-configuration-using-the-net-driver" target="_blank" rel="nofollow noopener noreferrer">apcupsd NIS server</a> to be
functional in case of outage).</p>



<p>See the graph in the top of the article, which describes my
hardware setup.</p>



<h2 class="wp-block-heading"><span id="Installation">Installation</span></h2>



<p>In all computers, MASTER and SLAVE(S), open a terminal and
type</p>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_911645" class="syntaxhighlighter  bash   "><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="bash functions">sudo</code> <code class="bash plain">apt-get </code><code class="bash functions">install</code> <code class="bash plain">apcupsd</code></div></div></td></tr></tbody></table></div></div></div>


<p>See more details in <a href="/blog/apc-ups-on-ubuntu-workstation" target="_blank" rel="nofollow noopener noreferrer">this post</a>.</p>



<h2 class="wp-block-heading"><span id="Configuration_ON_MASTER_COMPUTER">Configuration ON MASTER COMPUTER</span></h2>



<h3 class="wp-block-heading"><span id="STEP_1_-_Edit_main_configuration_file">STEP 1 – Edit main configuration file</span></h3>



<p>First, create a backup of main configuration file:</p>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_695974" class="syntaxhighlighter  bash  "><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="bash functions">sudo</code> <code class="bash functions">cp</code> <code class="bash plain">/etc/apcupsd/apcupsd</code><code class="bash plain">.conf </code><code class="bash plain">/etc/apcupsd/apcupsd</code><code class="bash plain">.conf.bak</code></div></div></td></tr></tbody></table></div></div></div>


<p>Using your favorite text editor (<var>nano</var> in my
case):</p>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_762385" class="syntaxhighlighter  bash "><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="bash functions">sudo</code> <code class="bash plain">nano </code><code class="bash plain">/etc/apcupsd/apcupsd</code><code class="bash plain">.conf</code></div></div></td></tr></tbody></table></div></div></div>


<p>Find and edit</p>



<ul><li><var>UPSCABLE</var>, <var>UPSTYPE</var>, <var>DEVICE</var>,
<var>POLLTIME</var></li><li><var>BATTERYLEVEL</var> and <var>MINUTES</var></li></ul>



<p>In most models, the following changes are enough.</p>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_886638" class="syntaxhighlighter  bash"><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div><div class="line number2 index1 alt1">2</div><div class="line number3 index2 alt2">3</div><div class="line number4 index3 alt1">4</div><div class="line number5 index4 alt2">5</div><div class="line number6 index5 alt1">6</div><div class="line number7 index6 alt2">7</div><div class="line number8 index7 alt1">8</div><div class="line number9 index8 alt2">9</div><div class="line number10 index9 alt1">10</div><div class="line number11 index10 alt2">11</div><div class="line number12 index11 alt1">12</div><div class="line number13 index12 alt2">13</div><div class="line number14 index13 alt1">14</div><div class="line number15 index14 alt2">15</div><div class="line number16 index15 alt1">16</div><div class="line number17 index16 alt2">17</div><div class="line number18 index17 alt1">18</div><div class="line number19 index18 alt2">19</div><div class="line number20 index19 alt1">20</div><div class="line number21 index20 alt2">21</div><div class="line number22 index21 alt1">22</div><div class="line number23 index22 alt2">23</div><div class="line number24 index23 alt1">24</div><div class="line number25 index24 alt2">25</div><div class="line number26 index25 alt1">26</div><div class="line number27 index26 alt2">27</div><div class="line number28 index27 alt1">28</div><div class="line number29 index28 alt2">29</div><div class="line number30 index29 alt1">30</div><div class="line number31 index30 alt2">31</div><div class="line number32 index31 alt1">32</div><div class="line number33 index32 alt2">33</div><div class="line number34 index33 alt1">34</div><div class="line number35 index34 alt2">35</div><div class="line number36 index35 alt1">36</div><div class="line number37 index36 alt2">37</div><div class="line number38 index37 alt1">38</div><div class="line number39 index38 alt2">39</div><div class="line number40 index39 alt1">40</div><div class="line number41 index40 alt2">41</div><div class="line number42 index41 alt1">42</div><div class="line number43 index42 alt2">43</div><div class="line number44 index43 alt1">44</div><div class="line number45 index44 alt2">45</div><div class="line number46 index45 alt1">46</div><div class="line number47 index46 alt2">47</div><div class="line number48 index47 alt1">48</div><div class="line number49 index48 alt2">49</div><div class="line number50 index49 alt1">50</div><div class="line number51 index50 alt2">51</div><div class="line number52 index51 alt1">52</div><div class="line number53 index52 alt2">53</div><div class="line number54 index53 alt1">54</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="bash comments">## apcupsd.conf v1.1 ##</code></div><div class="line number2 index1 alt1"><code class="bash comments">#</code></div><div class="line number3 index2 alt2"><code class="bash comments">#&nbsp; for apcupsd release 3.14.12 (29 March 2014) - debian</code></div><div class="line number4 index3 alt1"><code class="bash comments">#</code></div><div class="line number5 index4 alt2"><code class="bash comments"># "apcupsd" POSIX config file</code></div><div class="line number6 index5 alt1">&nbsp;</div><div class="line number7 index6 alt2"><code class="bash comments">#</code></div><div class="line number8 index7 alt1"><code class="bash comments"># ========= General configuration parameters ============</code></div><div class="line number9 index8 alt2"><code class="bash comments">#</code></div><div class="line number10 index9 alt1"><code class="bash plain">...</code></div><div class="line number11 index10 alt2"><code class="bash plain">UPSCABLE usb</code></div><div class="line number12 index11 alt1"><code class="bash plain">...</code></div><div class="line number13 index12 alt2"><code class="bash plain">UPSTYPE usb</code></div><div class="line number14 index13 alt1"><code class="bash plain">...</code></div><div class="line number15 index14 alt2"><code class="bash comments">#DEVICE /dev/ttyS0</code></div><div class="line number16 index15 alt1">&nbsp;</div><div class="line number17 index16 alt2"><code class="bash comments"># POLLTIME &lt;int&gt;</code></div><div class="line number18 index17 alt1"><code class="bash comments">#&nbsp;&nbsp; Interval (in seconds) at which apcupsd polls the UPS for status. This</code></div><div class="line number19 index18 alt2"><code class="bash comments">#&nbsp;&nbsp; setting applies both to directly-attached UPSes (UPSTYPE apcsmart, usb,</code></div><div class="line number20 index19 alt1"><code class="bash comments">#&nbsp;&nbsp; dumb) and networked UPSes (UPSTYPE net, snmp). Lowering this setting</code></div><div class="line number21 index20 alt2"><code class="bash comments">#&nbsp;&nbsp; will improve apcupsd's responsiveness to certain events at the cost of</code></div><div class="line number22 index21 alt1"><code class="bash comments">#&nbsp;&nbsp; higher CPU utilization. The default of 60 is appropriate for most</code></div><div class="line number23 index22 alt2"><code class="bash comments">#&nbsp;&nbsp; situations.</code></div><div class="line number24 index23 alt1"><code class="bash comments">#POLLTIME 60</code></div><div class="line number25 index24 alt2">&nbsp;</div><div class="line number26 index25 alt1"><code class="bash comments">#</code></div><div class="line number27 index26 alt2"><code class="bash comments"># ======== Configuration parameters used during power failures ==========</code></div><div class="line number28 index27 alt1"><code class="bash comments">#</code></div><div class="line number29 index28 alt2">&nbsp;</div><div class="line number30 index29 alt1"><code class="bash comments"># Note: BATTERYLEVEL, MINUTES, and TIMEOUT work in conjunction, so</code></div><div class="line number31 index30 alt2"><code class="bash comments"># the first that occurs will cause the initation of a shutdown.</code></div><div class="line number32 index31 alt1"><code class="bash plain">...</code></div><div class="line number33 index32 alt2"><code class="bash comments"># If during a power failure, the remaining battery percentage</code></div><div class="line number34 index33 alt1"><code class="bash comments"># (as reported by the UPS) is below or equal to BATTERYLEVEL,</code></div><div class="line number35 index34 alt2"><code class="bash comments"># apcupsd will initiate a system shutdown.</code></div><div class="line number36 index35 alt1"><code class="bash plain">BATTERYLEVEL 30</code></div><div class="line number37 index36 alt2"><code class="bash plain">...</code></div><div class="line number38 index37 alt1"><code class="bash comments"># If during a power failure, the remaining runtime in minutes</code></div><div class="line number39 index38 alt2"><code class="bash comments"># (as calculated internally by the UPS) is below or equal to MINUTES,</code></div><div class="line number40 index39 alt1"><code class="bash comments"># apcupsd, will initiate a system shutdown.</code></div><div class="line number41 index40 alt2"><code class="bash plain">MINUTES 10</code></div><div class="line number42 index41 alt1">&nbsp;</div><div class="line number43 index42 alt2"><code class="bash comments">#</code></div><div class="line number44 index43 alt1"><code class="bash comments"># ==== Configuration statements for Network Information Server ====</code></div><div class="line number45 index44 alt2"><code class="bash comments">#</code></div><div class="line number46 index45 alt1">&nbsp;</div><div class="line number47 index46 alt2"><code class="bash comments"># NETSERVER [ on | off ] on enables, off disables the network</code></div><div class="line number48 index47 alt1"><code class="bash comments">#&nbsp; information server.</code></div><div class="line number49 index48 alt2"><code class="bash plain">...</code></div><div class="line number50 index49 alt1"><code class="bash plain">NETSERVER on</code></div><div class="line number51 index50 alt2">&nbsp;</div><div class="line number52 index51 alt1"><code class="bash comments"># NISIP &lt;dotted notation ip address&gt;</code></div><div class="line number53 index52 alt2"><code class="bash plain">...</code></div><div class="line number54 index53 alt1"><code class="bash plain">NISIP 0.0.0.0</code></div></div></td></tr></tbody></table></div></div></div>


<h3 class="wp-block-heading"><span id="STEP_2_-_Edit_etcapcupsdhostsconf">STEP 2 – Edit etc/apcupsd/hosts.conf</span></h3>



<p>Using your favorite text editor (<var>nano</var> in my
case):</p>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_415151" class="syntaxhighlighter  bash "><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="bash functions">sudo</code> <code class="bash plain">nano </code><code class="bash plain">/etc/apcupsd/hosts</code><code class="bash plain">.conf</code></div></div></td></tr></tbody></table></div></div></div>


<p>This file contains the computers, protected by this UPS. In my
case:</p>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_845083" class="syntaxhighlighter  bash "><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div><div class="line number2 index1 alt1">2</div><div class="line number3 index2 alt2">3</div><div class="line number4 index3 alt1">4</div><div class="line number5 index4 alt2">5</div><div class="line number6 index5 alt1">6</div><div class="line number7 index6 alt2">7</div><div class="line number8 index7 alt1">8</div><div class="line number9 index8 alt2">9</div><div class="line number10 index9 alt1">10</div><div class="line number11 index10 alt2">11</div><div class="line number12 index11 alt1">12</div><div class="line number13 index12 alt2">13</div><div class="line number14 index13 alt1">14</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="bash comments"># Network UPS Tools - hosts.conf</code></div><div class="line number2 index1 alt1"><code class="bash comments">#</code></div><div class="line number3 index2 alt2"><code class="bash comments"># This file does double duty - it lists the systems that multimon will</code></div><div class="line number4 index3 alt1"><code class="bash comments"># monitor, and also specifies the systems that upsstats is allowed to</code></div><div class="line number5 index4 alt2"><code class="bash comments"># watch.&nbsp; It keeps people from feeding random addresses to upsstats,</code></div><div class="line number6 index5 alt1"><code class="bash comments"># among other things.&nbsp; upsimage also uses this file to know who it</code></div><div class="line number7 index6 alt2"><code class="bash comments"># may speak to. upsfstats too.</code></div><div class="line number8 index7 alt1"><code class="bash comments">#</code></div><div class="line number9 index8 alt2"><code class="bash comments"># Usage: list systems running upsd that you want to monitor</code></div><div class="line number10 index9 alt1"><code class="bash comments">#</code></div><div class="line number11 index10 alt2"><code class="bash comments"># MONITOR &lt;address&gt; "&lt;host description&gt;"</code></div><div class="line number12 index11 alt1">&nbsp;</div><div class="line number13 index12 alt2"><code class="bash plain">MONITOR 192.168.1.52 </code><code class="bash string">"Backup server"</code></div><div class="line number14 index13 alt1"><code class="bash plain">MONITOR 192.168.1.51 </code><code class="bash string">"Athena workstation"</code></div></div></td></tr></tbody></table></div></div></div>


<h3 class="wp-block-heading"><span id="STEP_3_-_Edit_etcdefaultapcupsd">STEP 3 – Edit /etc/default/apcupsd</span></h3>



<p>Using your favorite text editor (<var>nano</var> in my
case):</p>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_149343" class="syntaxhighlighter  bash "><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="bash functions">sudo</code> <code class="bash plain">nano </code><code class="bash plain">/etc/default/apcupsd</code></div></div></td></tr></tbody></table></div></div></div>


<p>set:</p>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_796185" class="syntaxhighlighter  plain"><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div><div class="line number2 index1 alt1">2</div><div class="line number3 index2 alt2">3</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="plain plain">...</code></div><div class="line number2 index1 alt1"><code class="plain plain">ISCONFIGURED=yes</code></div><div class="line number3 index2 alt2"><code class="plain plain">...</code></div></div></td></tr></tbody></table></div></div></div>


<h3 class="wp-block-heading"><span id="STEP_4_-_Finally_restart_apcupsd">STEP 4 – Finally, restart <var>apcupsd</var></span></h3>



<p>Open a terminal and type:</p>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_947867" class="syntaxhighlighter  bash "><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="bash functions">sudo</code> <code class="bash plain">systemctl restart apcupsd.service</code></div></div></td></tr></tbody></table></div></div></div>


<h2 class="wp-block-heading"><span id="Configuration_ON_SLAVE_COMPUTERS">Configuration ON SLAVE COMPUTER(S)</span></h2>



<h3 class="wp-block-heading"><span id="STEP_1_-_Edit_main_configuration_file1">STEP 1 – Edit main configuration file</span></h3>



<p>First, create a backup of main configuration file:</p>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_446054" class="syntaxhighlighter  bash "><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="bash functions">sudo</code> <code class="bash functions">cp</code> <code class="bash plain">/etc/apcupsd/apcupsd</code><code class="bash plain">.conf </code><code class="bash plain">/etc/apcupsd/apcupsd</code><code class="bash plain">.conf.bak</code></div></div></td></tr></tbody></table></div></div></div>


<p>Using your favorite text editor (<var>nano</var> in my
case):</p>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_631980" class="syntaxhighlighter  bash"><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="bash functions">sudo</code> <code class="bash plain">nano </code><code class="bash plain">/etc/apcupsd/apcupsd</code><code class="bash plain">.conf</code></div></div></td></tr></tbody></table></div></div></div>


<p>Find and edit</p>



<ul><li><var>UPSCABLE</var>, <var>UPSTYPE</var>, <var>DEVICE</var>,
<var>POLLTIME</var></li><li><var>BATTERYLEVEL</var> and <var>MINUTES</var></li></ul>



<p>In most models, the following changes are enough.</p>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_730523" class="syntaxhighlighter  bash"><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div><div class="line number2 index1 alt1">2</div><div class="line number3 index2 alt2">3</div><div class="line number4 index3 alt1">4</div><div class="line number5 index4 alt2">5</div><div class="line number6 index5 alt1">6</div><div class="line number7 index6 alt2">7</div><div class="line number8 index7 alt1">8</div><div class="line number9 index8 alt2">9</div><div class="line number10 index9 alt1">10</div><div class="line number11 index10 alt2">11</div><div class="line number12 index11 alt1">12</div><div class="line number13 index12 alt2">13</div><div class="line number14 index13 alt1">14</div><div class="line number15 index14 alt2">15</div><div class="line number16 index15 alt1">16</div><div class="line number17 index16 alt2">17</div><div class="line number18 index17 alt1">18</div><div class="line number19 index18 alt2">19</div><div class="line number20 index19 alt1">20</div><div class="line number21 index20 alt2">21</div><div class="line number22 index21 alt1">22</div><div class="line number23 index22 alt2">23</div><div class="line number24 index23 alt1">24</div><div class="line number25 index24 alt2">25</div><div class="line number26 index25 alt1">26</div><div class="line number27 index26 alt2">27</div><div class="line number28 index27 alt1">28</div><div class="line number29 index28 alt2">29</div><div class="line number30 index29 alt1">30</div><div class="line number31 index30 alt2">31</div><div class="line number32 index31 alt1">32</div><div class="line number33 index32 alt2">33</div><div class="line number34 index33 alt1">34</div><div class="line number35 index34 alt2">35</div><div class="line number36 index35 alt1">36</div><div class="line number37 index36 alt2">37</div><div class="line number38 index37 alt1">38</div><div class="line number39 index38 alt2">39</div><div class="line number40 index39 alt1">40</div><div class="line number41 index40 alt2">41</div><div class="line number42 index41 alt1">42</div><div class="line number43 index42 alt2">43</div><div class="line number44 index43 alt1">44</div><div class="line number45 index44 alt2">45</div><div class="line number46 index45 alt1">46</div><div class="line number47 index46 alt2">47</div><div class="line number48 index47 alt1">48</div><div class="line number49 index48 alt2">49</div><div class="line number50 index49 alt1">50</div><div class="line number51 index50 alt2">51</div><div class="line number52 index51 alt1">52</div><div class="line number53 index52 alt2">53</div><div class="line number54 index53 alt1">54</div><div class="line number55 index54 alt2">55</div><div class="line number56 index55 alt1">56</div><div class="line number57 index56 alt2">57</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="bash comments">## apcupsd.conf v1.1 ##</code></div><div class="line number2 index1 alt1"><code class="bash comments">#</code></div><div class="line number3 index2 alt2"><code class="bash comments">#&nbsp; for apcupsd release 3.14.12 (29 March 2014) - debian</code></div><div class="line number4 index3 alt1"><code class="bash comments">#</code></div><div class="line number5 index4 alt2"><code class="bash comments"># "apcupsd" POSIX config file</code></div><div class="line number6 index5 alt1">&nbsp;</div><div class="line number7 index6 alt2"><code class="bash comments">#</code></div><div class="line number8 index7 alt1"><code class="bash comments"># ========= General configuration parameters ============</code></div><div class="line number9 index8 alt2"><code class="bash comments">#</code></div><div class="line number10 index9 alt1"><code class="bash plain">...</code></div><div class="line number11 index10 alt2"><code class="bash plain">UPSCABLE ether</code></div><div class="line number12 index11 alt1"><code class="bash plain">...</code></div><div class="line number13 index12 alt2"><code class="bash plain">UPSTYPE net</code></div><div class="line number14 index13 alt1"><code class="bash plain">...</code></div><div class="line number15 index14 alt2"><code class="bash comments"># set the MASTER COMPUTER IP (192.168.1.52 in my case)</code></div><div class="line number16 index15 alt1"><code class="bash comments"># The default port for apcupsd is 3551</code></div><div class="line number17 index16 alt2"><code class="bash plain">DEVICE 192.168.1.52:3551</code></div><div class="line number18 index17 alt1">&nbsp;</div><div class="line number19 index18 alt2"><code class="bash comments"># POLLTIME &lt;int&gt;</code></div><div class="line number20 index19 alt1"><code class="bash comments">#&nbsp;&nbsp; Interval (in seconds) at which apcupsd polls the UPS for status. This</code></div><div class="line number21 index20 alt2"><code class="bash comments">#&nbsp;&nbsp; setting applies both to directly-attached UPSes (UPSTYPE apcsmart, usb,</code></div><div class="line number22 index21 alt1"><code class="bash comments">#&nbsp;&nbsp; dumb) and networked UPSes (UPSTYPE net, snmp). Lowering this setting</code></div><div class="line number23 index22 alt2"><code class="bash comments">#&nbsp;&nbsp; will improve apcupsd's responsiveness to certain events at the cost of</code></div><div class="line number24 index23 alt1"><code class="bash comments">#&nbsp;&nbsp; higher CPU utilization. The default of 60 is appropriate for most</code></div><div class="line number25 index24 alt2"><code class="bash comments">#&nbsp;&nbsp; situations.</code></div><div class="line number26 index25 alt1"><code class="bash plain">POLLTIME 10</code></div><div class="line number27 index26 alt2"><code class="bash plain">...</code></div><div class="line number28 index27 alt1">&nbsp;</div><div class="line number29 index28 alt2"><code class="bash comments">#</code></div><div class="line number30 index29 alt1"><code class="bash comments"># ======== Configuration parameters used during power failures ==========</code></div><div class="line number31 index30 alt2"><code class="bash comments">#</code></div><div class="line number32 index31 alt1">&nbsp;</div><div class="line number33 index32 alt2"><code class="bash comments"># Note: BATTERYLEVEL, MINUTES, and TIMEOUT work in conjunction, so</code></div><div class="line number34 index33 alt1"><code class="bash comments"># the first that occurs will cause the initation of a shutdown.</code></div><div class="line number35 index34 alt2"><code class="bash plain">...</code></div><div class="line number36 index35 alt1"><code class="bash comments"># If during a power failure, the remaining battery percentage</code></div><div class="line number37 index36 alt2"><code class="bash comments"># (as reported by the UPS) is below or equal to BATTERYLEVEL,</code></div><div class="line number38 index37 alt1"><code class="bash comments"># apcupsd will initiate a system shutdown.</code></div><div class="line number39 index38 alt2"><code class="bash plain">BATTERYLEVEL 40</code></div><div class="line number40 index39 alt1"><code class="bash plain">...</code></div><div class="line number41 index40 alt2"><code class="bash comments"># If during a power failure, the remaining runtime in minutes</code></div><div class="line number42 index41 alt1"><code class="bash comments"># (as calculated internally by the UPS) is below or equal to MINUTES,</code></div><div class="line number43 index42 alt2"><code class="bash comments"># apcupsd, will initiate a system shutdown.</code></div><div class="line number44 index43 alt1"><code class="bash plain">MINUTES 15</code></div><div class="line number45 index44 alt2">&nbsp;</div><div class="line number46 index45 alt1"><code class="bash comments">#</code></div><div class="line number47 index46 alt2"><code class="bash comments"># ==== Configuration statements for Network Information Server ====</code></div><div class="line number48 index47 alt1"><code class="bash comments">#</code></div><div class="line number49 index48 alt2">&nbsp;</div><div class="line number50 index49 alt1"><code class="bash comments"># NETSERVER [ on | off ] on enables, off disables the network</code></div><div class="line number51 index50 alt2"><code class="bash comments">#&nbsp; information server.</code></div><div class="line number52 index51 alt1"><code class="bash plain">...</code></div><div class="line number53 index52 alt2"><code class="bash plain">NETSERVER on</code></div><div class="line number54 index53 alt1">&nbsp;</div><div class="line number55 index54 alt2"><code class="bash comments"># NISIP &lt;dotted notation ip address&gt;</code></div><div class="line number56 index55 alt1"><code class="bash plain">...</code></div><div class="line number57 index56 alt2"><code class="bash plain">NISIP 0.0.0.0</code></div></div></td></tr></tbody></table></div></div></div>


<h3 class="wp-block-heading"><span id="STEP_2_-_Edit_etcdefaultapcupsd">STEP 2 – Edit /etc/default/apcupsd</span></h3>



<p>Using your favorite text editor (<var>nano</var> in my
case):</p>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_701053" class="syntaxhighlighter  bash   "><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="bash functions">sudo</code> <code class="bash plain">nano </code><code class="bash plain">/etc/default/apcupsd</code></div></div></td></tr></tbody></table></div></div></div>


<p>set:</p>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_296831" class="syntaxhighlighter  plain"><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div><div class="line number2 index1 alt1">2</div><div class="line number3 index2 alt2">3</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="plain plain">...</code></div><div class="line number2 index1 alt1"><code class="plain plain">ISCONFIGURED=yes</code></div><div class="line number3 index2 alt2"><code class="plain plain">...</code></div></div></td></tr></tbody></table></div></div></div>


<h3 class="wp-block-heading"><span id="STEP_3_-_Finally_restart_apcupsd">STEP 3 – Finally, restart <var>apcupsd</var></span></h3>



<p>Open a terminal and type:</p>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_978622" class="syntaxhighlighter  bash    "><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="bash functions">sudo</code> <code class="bash plain">systemctl restart apcupsd.service</code></div></div></td></tr></tbody></table></div></div></div>


<h2 class="wp-block-heading"><span id="Configuration_synopsis">Configuration synopsis</span></h2>



<p>Differences in MAIN configuration file between MASTER and SLAVE
setup:</p>



<figure class="wp-block-table alignfull is-style-stripes"><table><thead><tr><th>Parameter</th><th>Master</th><th>Slave</th></tr></thead><tbody><tr><td>UPSCABLE</td><td>usb</td><td>ether</td></tr><tr><td>UPSTYPE</td><td>usb</td><td>net</td></tr><tr><td>DEVICE</td><td>#DEVICE …</td><td>master-ip:3551</td></tr><tr><td>POLLTIME</td><td>60</td><td>10</td></tr></tbody></table></figure>



<p><strong>CAUTION</strong>: Pay attention to set
<var>BATTERYLEVEL</var> and <var>MINUTES</var> properly, so in case
of outage SLAVE(S) to shutdown before MASTER.</p>



<h2 class="wp-block-heading"><span id="View_logs">View logs</span></h2>



<p>To view apcupsd logs, open a terminal and type:</p>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_334090" class="syntaxhighlighter  bash"><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="bash functions">tail</code> <code class="bash plain">/var/log/apcupsd</code><code class="bash plain">.events</code></div></div></td></tr></tbody></table></div></div></div>


<h2 class="wp-block-heading"><span id="Command_line_interface">Command line interface</span></h2>



<p>To get information about your UPS status, use the command:</p>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_175144" class="syntaxhighlighter  bash "><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="bash plain">apcaccess</code></div></div></td></tr></tbody></table></div></div></div>


<h3 class="wp-block-heading"><span id="Output_in_MASTER_host_name_atlas">Output in MASTER (host name “atlas”)</span></h3>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_838675" class="syntaxhighlighter  plain"><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div><div class="line number2 index1 alt1">2</div><div class="line number3 index2 alt2">3</div><div class="line number4 index3 alt1">4</div><div class="line number5 index4 alt2">5</div><div class="line number6 index5 alt1">6</div><div class="line number7 index6 alt2">7</div><div class="line number8 index7 alt1">8</div><div class="line number9 index8 alt2">9</div><div class="line number10 index9 alt1">10</div><div class="line number11 index10 alt2">11</div><div class="line number12 index11 alt1">12</div><div class="line number13 index12 alt2">13</div><div class="line number14 index13 alt1">14</div><div class="line number15 index14 alt2">15</div><div class="line number16 index15 alt1">16</div><div class="line number17 index16 alt2">17</div><div class="line number18 index17 alt1">18</div><div class="line number19 index18 alt2">19</div><div class="line number20 index19 alt1">20</div><div class="line number21 index20 alt2">21</div><div class="line number22 index21 alt1">22</div><div class="line number23 index22 alt2">23</div><div class="line number24 index23 alt1">24</div><div class="line number25 index24 alt2">25</div><div class="line number26 index25 alt1">26</div><div class="line number27 index26 alt2">27</div><div class="line number28 index27 alt1">28</div><div class="line number29 index28 alt2">29</div><div class="line number30 index29 alt1">30</div><div class="line number31 index30 alt2">31</div><div class="line number32 index31 alt1">32</div><div class="line number33 index32 alt2">33</div><div class="line number34 index33 alt1">34</div><div class="line number35 index34 alt2">35</div><div class="line number36 index35 alt1">36</div><div class="line number37 index36 alt2">37</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="plain plain">APC&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : 001,036,0873</code></div><div class="line number2 index1 alt1"><code class="plain plain">DATE&nbsp;&nbsp;&nbsp;&nbsp; : 2016-12-15 20:08:22 +0200</code></div><div class="line number3 index2 alt2"><code class="plain plain">HOSTNAME : atlas</code></div><div class="line number4 index3 alt1"><code class="plain plain">VERSION&nbsp; : 3.14.12 (29 March 2014) debian</code></div><div class="line number5 index4 alt2"><code class="plain plain">UPSNAME&nbsp; : atlas-m</code></div><div class="line number6 index5 alt1"><code class="plain plain">CABLE&nbsp;&nbsp;&nbsp; : USB Cable</code></div><div class="line number7 index6 alt2"><code class="plain plain">DRIVER&nbsp;&nbsp; : USB UPS Driver</code></div><div class="line number8 index7 alt1"><code class="plain plain">UPSMODE&nbsp; : Stand Alone</code></div><div class="line number9 index8 alt2"><code class="plain plain">STARTTIME: 2016-12-15 20:02:22 +0200</code></div><div class="line number10 index9 alt1"><code class="plain plain">MODEL&nbsp;&nbsp;&nbsp; : Back-UPS RS 1500G</code></div><div class="line number11 index10 alt2"><code class="plain plain">STATUS&nbsp;&nbsp; : ONLINE</code></div><div class="line number12 index11 alt1"><code class="plain plain">LINEV&nbsp;&nbsp;&nbsp; : 223.0 Volts</code></div><div class="line number13 index12 alt2"><code class="plain plain">LOADPCT&nbsp; : 16.0 Percent</code></div><div class="line number14 index13 alt1"><code class="plain plain">BCHARGE&nbsp; : 100.0 Percent</code></div><div class="line number15 index14 alt2"><code class="plain plain">TIMELEFT : 42.8 Minutes</code></div><div class="line number16 index15 alt1"><code class="plain plain">MBATTCHG : 30 Percent</code></div><div class="line number17 index16 alt2"><code class="plain plain">MINTIMEL : 10 Minutes</code></div><div class="line number18 index17 alt1"><code class="plain plain">MAXTIME&nbsp; : 0 Seconds</code></div><div class="line number19 index18 alt2"><code class="plain plain">SENSE&nbsp;&nbsp;&nbsp; : Medium</code></div><div class="line number20 index19 alt1"><code class="plain plain">LOTRANS&nbsp; : 176.0 Volts</code></div><div class="line number21 index20 alt2"><code class="plain plain">HITRANS&nbsp; : 294.0 Volts</code></div><div class="line number22 index21 alt1"><code class="plain plain">ALARMDEL : No alarm</code></div><div class="line number23 index22 alt2"><code class="plain plain">BATTV&nbsp;&nbsp;&nbsp; : 27.2 Volts</code></div><div class="line number24 index23 alt1"><code class="plain plain">LASTXFER : Automatic or explicit self test</code></div><div class="line number25 index24 alt2"><code class="plain plain">NUMXFERS : 0</code></div><div class="line number26 index25 alt1"><code class="plain plain">TONBATT&nbsp; : 0 Seconds</code></div><div class="line number27 index26 alt2"><code class="plain plain">CUMONBATT: 0 Seconds</code></div><div class="line number28 index27 alt1"><code class="plain plain">XOFFBATT : N/A</code></div><div class="line number29 index28 alt2"><code class="plain plain">SELFTEST : NO</code></div><div class="line number30 index29 alt1"><code class="plain plain">STATFLAG : 0x05000008</code></div><div class="line number31 index30 alt2"><code class="plain plain">SERIALNO : 3Q1106X37131</code></div><div class="line number32 index31 alt1"><code class="plain plain">BATTDATE : 2012-07-05</code></div><div class="line number33 index32 alt2"><code class="plain plain">NOMINV&nbsp;&nbsp; : 230 Volts</code></div><div class="line number34 index33 alt1"><code class="plain plain">NOMBATTV : 24.0 Volts</code></div><div class="line number35 index34 alt2"><code class="plain plain">NOMPOWER : 865 Watts</code></div><div class="line number36 index35 alt1"><code class="plain plain">FIRMWARE : 878.L4 .I USB FW:L4</code></div><div class="line number37 index36 alt2"><code class="plain plain">END APC&nbsp; : 2016-12-15 20:08:24 +0200</code></div></div></td></tr></tbody></table></div></div></div>


<h3 class="wp-block-heading"><span id="Output_in_SLAVE_host_name_athena">Output in SLAVE (host name “athena”)</span></h3>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_497569" class="syntaxhighlighter  plain"><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div><div class="line number2 index1 alt1">2</div><div class="line number3 index2 alt2">3</div><div class="line number4 index3 alt1">4</div><div class="line number5 index4 alt2">5</div><div class="line number6 index5 alt1">6</div><div class="line number7 index6 alt2">7</div><div class="line number8 index7 alt1">8</div><div class="line number9 index8 alt2">9</div><div class="line number10 index9 alt1">10</div><div class="line number11 index10 alt2">11</div><div class="line number12 index11 alt1">12</div><div class="line number13 index12 alt2">13</div><div class="line number14 index13 alt1">14</div><div class="line number15 index14 alt2">15</div><div class="line number16 index15 alt1">16</div><div class="line number17 index16 alt2">17</div><div class="line number18 index17 alt1">18</div><div class="line number19 index18 alt2">19</div><div class="line number20 index19 alt1">20</div><div class="line number21 index20 alt2">21</div><div class="line number22 index21 alt1">22</div><div class="line number23 index22 alt2">23</div><div class="line number24 index23 alt1">24</div><div class="line number25 index24 alt2">25</div><div class="line number26 index25 alt1">26</div><div class="line number27 index26 alt2">27</div><div class="line number28 index27 alt1">28</div><div class="line number29 index28 alt2">29</div><div class="line number30 index29 alt1">30</div><div class="line number31 index30 alt2">31</div><div class="line number32 index31 alt1">32</div><div class="line number33 index32 alt2">33</div><div class="line number34 index33 alt1">34</div><div class="line number35 index34 alt2">35</div><div class="line number36 index35 alt1">36</div><div class="line number37 index36 alt2">37</div><div class="line number38 index37 alt1">38</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="plain plain">APC&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : 001,037,0934</code></div><div class="line number2 index1 alt1"><code class="plain plain">DATE&nbsp;&nbsp;&nbsp;&nbsp; : 2016-12-15 20:07:43 +0200</code></div><div class="line number3 index2 alt2"><code class="plain plain">HOSTNAME : athena</code></div><div class="line number4 index3 alt1"><code class="plain plain">VERSION&nbsp; : 3.14.12 (29 March 2014) debian</code></div><div class="line number5 index4 alt2"><code class="plain plain">UPSNAME&nbsp; : atlas-m</code></div><div class="line number6 index5 alt1"><code class="plain plain">CABLE&nbsp;&nbsp;&nbsp; : Ethernet Link</code></div><div class="line number7 index6 alt2"><code class="plain plain">DRIVER&nbsp;&nbsp; : NETWORK UPS Driver</code></div><div class="line number8 index7 alt1"><code class="plain plain">UPSMODE&nbsp; : Stand Alone</code></div><div class="line number9 index8 alt2"><code class="plain plain">STARTTIME: 2016-12-15 20:07:43 +0200</code></div><div class="line number10 index9 alt1"><code class="plain plain">MASTERUPD: 2016-12-15 20:07:43 +0200</code></div><div class="line number11 index10 alt2"><code class="plain plain">MASTER&nbsp;&nbsp; : 192.168.1.52:3551</code></div><div class="line number12 index11 alt1"><code class="plain plain">MODEL&nbsp;&nbsp;&nbsp; : Back-UPS RS 1500G</code></div><div class="line number13 index12 alt2"><code class="plain plain">STATUS&nbsp;&nbsp; : ONLINE SLAVE</code></div><div class="line number14 index13 alt1"><code class="plain plain">LINEV&nbsp;&nbsp;&nbsp; : 224.0 Volts</code></div><div class="line number15 index14 alt2"><code class="plain plain">LOADPCT&nbsp; : 12.0 Percent</code></div><div class="line number16 index15 alt1"><code class="plain plain">BCHARGE&nbsp; : 100.0 Percent</code></div><div class="line number17 index16 alt2"><code class="plain plain">TIMELEFT : 53.6 Minutes</code></div><div class="line number18 index17 alt1"><code class="plain plain">MBATTCHG : 40 Percent</code></div><div class="line number19 index18 alt2"><code class="plain plain">MINTIMEL : 15 Minutes</code></div><div class="line number20 index19 alt1"><code class="plain plain">MAXTIME&nbsp; : 0 Seconds</code></div><div class="line number21 index20 alt2"><code class="plain plain">SENSE&nbsp;&nbsp;&nbsp; : Medium</code></div><div class="line number22 index21 alt1"><code class="plain plain">LOTRANS&nbsp; : 176.0 Volts</code></div><div class="line number23 index22 alt2"><code class="plain plain">HITRANS&nbsp; : 294.0 Volts</code></div><div class="line number24 index23 alt1"><code class="plain plain">BATTV&nbsp;&nbsp;&nbsp; : 27.2 Volts</code></div><div class="line number25 index24 alt2"><code class="plain plain">LASTXFER : Automatic or explicit self test</code></div><div class="line number26 index25 alt1"><code class="plain plain">NUMXFERS : 0</code></div><div class="line number27 index26 alt2"><code class="plain plain">TONBATT&nbsp; : 0 Seconds</code></div><div class="line number28 index27 alt1"><code class="plain plain">CUMONBATT: 0 Seconds</code></div><div class="line number29 index28 alt2"><code class="plain plain">XOFFBATT : N/A</code></div><div class="line number30 index29 alt1"><code class="plain plain">SELFTEST : NO</code></div><div class="line number31 index30 alt2"><code class="plain plain">STATFLAG : 0x05000408</code></div><div class="line number32 index31 alt1"><code class="plain plain">SERIALNO : 3Q1106X37131</code></div><div class="line number33 index32 alt2"><code class="plain plain">BATTDATE : 2012-07-05</code></div><div class="line number34 index33 alt1"><code class="plain plain">NOMINV&nbsp;&nbsp; : 230 Volts</code></div><div class="line number35 index34 alt2"><code class="plain plain">NOMBATTV : 24.0 Volts</code></div><div class="line number36 index35 alt1"><code class="plain plain">NOMPOWER : 865 Watts</code></div><div class="line number37 index36 alt2"><code class="plain plain">FIRMWARE : 878.L4 .I USB FW:L4</code></div><div class="line number38 index37 alt1"><code class="plain plain">END APC&nbsp; : 2016-12-15 20:07:46 +0200</code></div></div></td></tr></tbody></table></div></div></div>


<h2 class="wp-block-heading"><span id="Web_interface">Web interface</span></h2>



<p><a href="http://www.apcupsd.com/" target="_blank" rel="nofollow noopener noreferrer">apcupsd</a> offers a handy web interface to monitor your
UPS. You have to install it in MASTER COMPUTER and optionally in
SLAVE(S). To install it, open a terminal and type</p>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_262075" class="syntaxhighlighter  bash"><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="bash functions">sudo</code> <code class="bash plain">apt-get </code><code class="bash functions">install</code> <code class="bash plain">apcupsd-cgi</code></div></div></td></tr></tbody></table></div></div></div>


<p>Of course, a web server is needed to use the web interface. For
example, to install <a href="https://httpd.apache.org/" target="_blank" rel="nofollow noopener noreferrer">Apache</a> (if not installed):</p>


<div class="wp-block-syntaxhighlighter-code "><div><div id="highlighter_736178" class="syntaxhighlighter  bash"><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="bash functions">sudo</code> <code class="bash plain">apt-get </code><code class="bash functions">install</code> <code class="bash plain">apache2</code></div></div></td></tr></tbody></table></div></div></div>


<p>To access web interface, point your browser to</p>



<p>
<strong>http://COMPUTER-IP/cgi-bin/apcupsd/multimon.cgi</strong></p>



<p>Here is the main page:</p>



<figure class="wp-block-image size-large fbx-instance"><a href="https://www.pontikis.net/wp-content/uploads/2016/12/apcupsd-cgi-01.png" class="oceanwp-lightbox fbx-link"><img decoding="async" src="https://www.pontikis.net/wp-content/uploads/2016/12/apcupsd-cgi-01.png" alt="" class="wp-image-920"></a></figure>



<p>To get details, click the “Local host” link. The “All data” link
is similar to <code>apcaccess</code> output. See screenshots in
<a href="/blog/apc-ups-on-ubuntu-workstation" target="_blank" rel="nofollow noopener noreferrer">this post</a>.</p>



<h2 class="wp-block-heading"><span id="Graphical_interface_gapcmon">Graphical interface (gapcmon)</span></h2>



<p>Unfortunately <a href="http://gapcmon.sourceforge.net/" target="_blank" rel="nofollow noopener noreferrer">gapcmon</a> is not yet available for latest
Ubuntu versions (as Xenial 16.04 etc). See <a href="https://code.launchpad.net/ubuntu/+source/gapcmon" target="_blank" rel="nofollow noopener noreferrer">here</a> for details.</p>



<p>However, this is how the main screen looks like:</p>



<figure class="wp-block-image size-large fbx-instance"><a href="https://www.pontikis.net/wp-content/uploads/2016/12/gapcmon-01.png" class="oceanwp-lightbox fbx-link"><img decoding="async" src="https://www.pontikis.net/wp-content/uploads/2016/12/gapcmon-01.png" alt="" class="wp-image-921"></a></figure>



<p>See more screenshots in <a href="/blog/apc-ups-on-ubuntu-workstation" target="_blank" rel="nofollow noopener noreferrer">this post</a>.</p>



<h2 class="wp-block-heading"><span id="Test_your_UPS">Test your UPS</span></h2>



<p>See details in <a href="/blog/apc-ups-on-ubuntu-workstation" target="_blank" rel="nofollow noopener noreferrer">this post</a>.</p>
<div class="saboxplugin-wrap" itemtype="http://schema.org/Person" itemscope="" itemprop="author"><div class="saboxplugin-tab"><div class="saboxplugin-gravatar"><img alt="Christos Pontikis" src="https://secure.gravatar.com/avatar/674cfeb06ce77d9ba3e944505f68f9d9?s=100&amp;d=mm&amp;r=g" srcset="https://secure.gravatar.com/avatar/674cfeb06ce77d9ba3e944505f68f9d9?s=200&amp;d=mm&amp;r=g 2x" class="avatar avatar-100 photo" height="100" width="100" itemprop="image"></div><div class="saboxplugin-authorname"><a href="https://www.pontikis.net/author/pontikis" class="vcard author" rel="author"><span class="fn">Christos Pontikis</span></a></div><div class="saboxplugin-desc"><div itemprop="description"><p>Entrepreneur | Full-stack developer | Founder of <a href="https://www.medisign-ltd.com" rel="nofollow noopener noreferrer">MediSign Ltd</a>. I have over 15 years of <a href="https://www.visualcv.com/christos-pontikis/" rel="nofollow noopener noreferrer">professional experience</a> designing and developing web applications. I am also very experienced in managing (web) projects.</p>
</div></div><div class="saboxplugin-web sab-web-position"><a href="https://www.pontikis.gr/en" target="_blank" rel="nofollow noopener">www.pontikis.gr/en</a></div><div class="clearfix"></div><div class="saboxplugin-socials "><a title="Facebook" target="_blank" href="https://facebook.com/chr.pontikis" rel="nofollow noopener" class="saboxplugin-icon-grey"><svg aria-hidden="true" class="sab-facebook" role="img" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 264 512"><path fill="currentColor" d="M76.7 512V283H0v-91h76.7v-71.7C76.7 42.4 124.3 0 193.8 0c33.3 0 61.9 2.5 70.2 3.6V85h-48.2c-37.8 0-45.1 18-45.1 44.3V192H256l-11.7 91h-73.6v229"></path></svg></a><a title="Twitter" target="_blank" href="https://www.twitter.com/cpontikis" rel="nofollow noopener" class="saboxplugin-icon-grey"><svg aria-hidden="true" class="sab-twitter" role="img" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512"><path fill="currentColor" d="M459.37 151.716c.325 4.548.325 9.097.325 13.645 0 138.72-105.583 298.558-298.558 298.558-59.452 0-114.68-17.219-161.137-47.106 8.447.974 16.568 1.299 25.34 1.299 49.055 0 94.213-16.568 130.274-44.832-46.132-.975-84.792-31.188-98.112-72.772 6.498.974 12.995 1.624 19.818 1.624 9.421 0 18.843-1.3 27.614-3.573-48.081-9.747-84.143-51.98-84.143-102.985v-1.299c13.969 7.797 30.214 12.67 47.431 13.319-28.264-18.843-46.781-51.005-46.781-87.391 0-19.492 5.197-37.36 14.294-52.954 51.655 63.675 129.3 105.258 216.365 109.807-1.624-7.797-2.599-15.918-2.599-24.04 0-57.828 46.782-104.934 104.934-104.934 30.213 0 57.502 12.67 76.67 33.137 23.715-4.548 46.456-13.32 66.599-25.34-7.798 24.366-24.366 44.833-46.132 57.827 21.117-2.273 41.584-8.122 60.426-16.243-14.292 20.791-32.161 39.308-52.628 54.253z"></path></svg></a><a title="Github" target="_blank" href="https://github.com/pontikis" rel="nofollow noopener" class="saboxplugin-icon-grey"><svg aria-hidden="true" class="sab-github" role="img" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 496 512"><path fill="currentColor" d="M165.9 397.4c0 2-2.3 3.6-5.2 3.6-3.3.3-5.6-1.3-5.6-3.6 0-2 2.3-3.6 5.2-3.6 3-.3 5.6 1.3 5.6 3.6zm-31.1-4.5c-.7 2 1.3 4.3 4.3 4.9 2.6 1 5.6 0 6.2-2s-1.3-4.3-4.3-5.2c-2.6-.7-5.5.3-6.2 2.3zm44.2-1.7c-2.9.7-4.9 2.6-4.6 4.9.3 2 2.9 3.3 5.9 2.6 2.9-.7 4.9-2.6 4.6-4.6-.3-1.9-3-3.2-5.9-2.9zM244.8 8C106.1 8 0 113.3 0 252c0 110.9 69.8 205.8 169.5 239.2 12.8 2.3 17.3-5.6 17.3-12.1 0-6.2-.3-40.4-.3-61.4 0 0-70 15-84.7-29.8 0 0-11.4-29.1-27.8-36.6 0 0-22.9-15.7 1.6-15.4 0 0 24.9 2 38.6 25.8 21.9 38.6 58.6 27.5 72.9 20.9 2.3-16 8.8-27.1 16-33.7-55.9-6.2-112.3-14.3-112.3-110.5 0-27.5 7.6-41.3 23.6-58.9-2.6-6.5-11.1-33.3 2.6-67.9 20.9-6.5 69 27 69 27 20-5.6 41.5-8.5 62.8-8.5s42.8 2.9 62.8 8.5c0 0 48.1-33.6 69-27 13.7 34.7 5.2 61.4 2.6 67.9 16 17.7 25.8 31.5 25.8 58.9 0 96.5-58.9 104.2-114.8 110.5 9.2 7.9 17 22.9 17 46.4 0 33.7-.3 75.4-.3 83.6 0 6.5 4.6 14.4 17.3 12.1C428.2 457.8 496 362.9 496 252 496 113.3 383.5 8 244.8 8zM97.2 352.9c-1.3 1-1 3.3.7 5.2 1.6 1.6 3.9 2.3 5.2 1 1.3-1 1-3.3-.7-5.2-1.6-1.6-3.9-2.3-5.2-1zm-10.8-8.1c-.7 1.3.3 2.9 2.3 3.9 1.6 1 3.6.7 4.3-.7.7-1.3-.3-2.9-2.3-3.9-2-.6-3.6-.3-4.3.7zm32.4 35.6c-1.6 1.3-1 4.3 1.3 6.2 2.3 2.3 5.2 2.6 6.5 1 1.3-1.3.7-4.3-1.3-6.2-2.2-2.3-5.2-2.6-6.5-1zm-11.4-14.7c-1.6 1-1.6 3.6 0 5.9 1.6 2.3 4.3 3.3 5.6 2.3 1.6-1.3 1.6-3.9 0-6.2-1.4-2.3-4-3.3-5.6-2z"></path></svg></a><a title="Stackoverflow" target="_blank" href="https://stackoverflow.com/users/1008799/christos-pontikis" rel="nofollow noopener" class="saboxplugin-icon-grey"><svg aria-hidden="true" class="sab-stackoverflow" role="img" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 384 512"><path fill="currentColor" d="M293.7 300l-181.2-84.5 16.7-36.5 181.3 84.7-16.8 36.3zm48-76L188.2 95.7l-25.5 30.8 153.5 128.3 25.5-30.8zm39.6-31.7L262 32l-32 24 119.3 160.3 32-24zM290.7 311L95 269.7 86.8 309l195.7 41 8.2-39zm31.6 129H42.7V320h-40v160h359.5V320h-40v120zm-39.8-80h-200v39.7h200V360z"></path></svg></a><a title="Linkedin" target="_blank" href="https://www.linkedin.com/in/pontikis/" rel="nofollow noopener" class="saboxplugin-icon-grey"><svg aria-hidden="true" class="sab-linkedin" role="img" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 448 512"><path fill="currentColor" d="M100.3 480H7.4V180.9h92.9V480zM53.8 140.1C24.1 140.1 0 115.5 0 85.8 0 56.1 24.1 32 53.8 32c29.7 0 53.8 24.1 53.8 53.8 0 29.7-24.1 54.3-53.8 54.3zM448 480h-92.7V334.4c0-34.7-.7-79.2-48.3-79.2-48.3 0-55.7 37.7-55.7 76.7V480h-92.8V180.9h89.1v40.8h1.3c12.4-23.5 42.7-48.3 87.9-48.3 94 0 111.3 61.9 111.3 142.3V480z"></path></svg></a><a title="Instagram" target="_blank" href="https://www.instagram.com/christos.pontikis" rel="nofollow noopener" class="saboxplugin-icon-grey"><svg aria-hidden="true" class="sab-instagram" role="img" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 448 512"><path fill="currentColor" d="M224.1 141c-63.6 0-114.9 51.3-114.9 114.9s51.3 114.9 114.9 114.9S339 319.5 339 255.9 287.7 141 224.1 141zm0 189.6c-41.1 0-74.7-33.5-74.7-74.7s33.5-74.7 74.7-74.7 74.7 33.5 74.7 74.7-33.6 74.7-74.7 74.7zm146.4-194.3c0 14.9-12 26.8-26.8 26.8-14.9 0-26.8-12-26.8-26.8s12-26.8 26.8-26.8 26.8 12 26.8 26.8zm76.1 27.2c-1.7-35.9-9.9-67.7-36.2-93.9-26.2-26.2-58-34.4-93.9-36.2-37-2.1-147.9-2.1-184.9 0-35.8 1.7-67.6 9.9-93.9 36.1s-34.4 58-36.2 93.9c-2.1 37-2.1 147.9 0 184.9 1.7 35.9 9.9 67.7 36.2 93.9s58 34.4 93.9 36.2c37 2.1 147.9 2.1 184.9 0 35.9-1.7 67.7-9.9 93.9-36.2 26.2-26.2 34.4-58 36.2-93.9 2.1-37 2.1-147.8 0-184.8zM398.8 388c-7.8 19.6-22.9 34.7-42.6 42.6-29.5 11.7-99.5 9-132.1 9s-102.7 2.6-132.1-9c-19.6-7.8-34.7-22.9-42.6-42.6-11.7-29.5-9-99.5-9-132.1s-2.6-102.7 9-132.1c7.8-19.6 22.9-34.7 42.6-42.6 29.5-11.7 99.5-9 132.1-9s102.7-2.6 132.1 9c19.6 7.8 34.7 22.9 42.6 42.6 11.7 29.5 9 99.5 9 132.1s2.7 102.7-9 132.1z"></path></svg></a><a title="Vk" target="_blank" href="https://vk.com/pontikis" rel="nofollow noopener" class="saboxplugin-icon-grey"><svg aria-hidden="true" class="sab-vk" role="img" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 576 512"><path fill="currentColor" d="M545 117.7c3.7-12.5 0-21.7-17.8-21.7h-58.9c-15 0-21.9 7.9-25.6 16.7 0 0-30 73.1-72.4 120.5-13.7 13.7-20 18.1-27.5 18.1-3.7 0-9.4-4.4-9.4-16.9V117.7c0-15-4.2-21.7-16.6-21.7h-92.6c-9.4 0-15 7-15 13.5 0 14.2 21.2 17.5 23.4 57.5v86.8c0 19-3.4 22.5-10.9 22.5-20 0-68.6-73.4-97.4-157.4-5.8-16.3-11.5-22.9-26.6-22.9H38.8c-16.8 0-20.2 7.9-20.2 16.7 0 15.6 20 93.1 93.1 195.5C160.4 378.1 229 416 291.4 416c37.5 0 42.1-8.4 42.1-22.9 0-66.8-3.4-73.1 15.4-73.1 8.7 0 23.7 4.4 58.7 38.1 40 40 46.6 57.9 69 57.9h58.9c16.8 0 25.3-8.4 20.4-25-11.2-34.9-86.9-106.7-90.3-111.5-8.7-11.2-6.2-16.2 0-26.2.1-.1 72-101.3 79.4-135.6z"></path></svg></a><a title="Wordpress" target="_blank" href="https://profiles.wordpress.org/pontikis" rel="nofollow noopener" class="saboxplugin-icon-grey"><svg aria-hidden="true" class="sab-wordpress" role="img" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512"><path fill="currentColor" d="M61.7 169.4l101.5 278C92.2 413 43.3 340.2 43.3 256c0-30.9 6.6-60.1 18.4-86.6zm337.9 75.9c0-26.3-9.4-44.5-17.5-58.7-10.8-17.5-20.9-32.4-20.9-49.9 0-19.6 14.8-37.8 35.7-37.8.9 0 1.8.1 2.8.2-37.9-34.7-88.3-55.9-143.7-55.9-74.3 0-139.7 38.1-177.8 95.9 5 .2 9.7.3 13.7.3 22.2 0 56.7-2.7 56.7-2.7 11.5-.7 12.8 16.2 1.4 17.5 0 0-11.5 1.3-24.3 2l77.5 230.4L249.8 247l-33.1-90.8c-11.5-.7-22.3-2-22.3-2-11.5-.7-10.1-18.2 1.3-17.5 0 0 35.1 2.7 56 2.7 22.2 0 56.7-2.7 56.7-2.7 11.5-.7 12.8 16.2 1.4 17.5 0 0-11.5 1.3-24.3 2l76.9 228.7 21.2-70.9c9-29.4 16-50.5 16-68.7zm-139.9 29.3l-63.8 185.5c19.1 5.6 39.2 8.7 60.1 8.7 24.8 0 48.5-4.3 70.6-12.1-.6-.9-1.1-1.9-1.5-2.9l-65.4-179.2zm183-120.7c.9 6.8 1.4 14 1.4 21.9 0 21.6-4 45.8-16.2 76.2l-65 187.9C426.2 403 468.7 334.5 468.7 256c0-37-9.4-71.8-26-102.1zM504 256c0 136.8-111.3 248-248 248C119.2 504 8 392.7 8 256 8 119.2 119.2 8 256 8c136.7 0 248 111.2 248 248zm-11.4 0c0-130.5-106.2-236.6-236.6-236.6C125.5 19.4 19.4 125.5 19.4 256S125.6 492.6 256 492.6c130.5 0 236.6-106.1 236.6-236.6z"></path></svg></a><a title="User email" target="_self" href="mailto:pontikis@gmail.com" rel="nofollow noopener" class="saboxplugin-icon-grey"><svg aria-hidden="true" class="sab-user_email" role="img" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512"><path fill="currentColor" d="M502.3 190.8c3.9-3.1 9.7-.2 9.7 4.7V400c0 26.5-21.5 48-48 48H48c-26.5 0-48-21.5-48-48V195.6c0-5 5.7-7.8 9.7-4.7 22.4 17.4 52.1 39.5 154.1 113.6 21.1 15.4 56.7 47.8 92.2 47.6 35.7.3 72-32.8 92.3-47.6 102-74.1 131.6-96.3 154-113.7zM256 320c23.2.4 56.6-29.2 73.4-41.4 132.7-96.3 142.8-104.7 173.4-128.7 5.8-4.5 9.2-11.5 9.2-18.9v-19c0-26.5-21.5-48-48-48H48C21.5 64 0 85.5 0 112v19c0 7.4 3.4 14.3 9.2 18.9 30.6 23.9 40.7 32.4 173.4 128.7 16.8 12.2 50.2 41.8 73.4 41.4z"></path></svg></a></div></div></div>
</div><!-- .entry -->

</article>