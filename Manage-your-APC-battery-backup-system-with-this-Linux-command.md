# Source & Copyright
[https://opensource.com/article/21/12/linux-apcupsd](https://opensource.com/article/21/12/linux-apcupsd)
<div class="region region-content">
    <div id="block-osdc-page-title" class="block block-core block-page-title-block">
   <h1 class="published page-title">
    <span class="field field--name-title field--type-string field--label-hidden">Manage your APC battery backup system with this Linux command</span>
      </h1>
  </div>

<div id="block-mainpagecontent" class="block block-system block-system-main-block">
<article class="node node--type-article node--promoted node--view-mode-full">
  <div class="article__subhead">### Protect yourself from power incidents by running a simple utility: apcupsd.</div>
      <footer class="author__meta">
      <div class="author__submitted">
        <div class="author__list">
          By 
<article class="profile">
            <a href="/users/dboth" hreflang="en">David Both</a>
      <span class="user-attributes">(Correspondent)</span>
</article>
        </div>
        <div class="author__meta-date-container">
                    <span class="author__meta-date">December 17, 2021</span>          <span class="author__date-pipe">|</span>
          <a href="#comments"><span class="author__comment-count">1 Comment </span></a>
          <span class="author__date-pipe">|</span>
          <pfe-readtime class="pf-global--FontSize--lg PFElement" for="#article_content" word-count="1961" wpm="228" template="%t min read" lang="en" pfelement="" type="content">%t min read</pfe-readtime>
        </div>
      </div>
    </footer>
    <div id="article_content" class="author__content">
      <div class="layout layout--onecol">
    <div class="layout__region layout__region--content">
      <div class="block block-layout-builder block-extra-field-blocknodearticlerate-rate-widget">
      <div class="rate-widget thumbsup"><form class="node-article-68946-updown-rate-widget-0 vote-form" id="rate-widget-base-form" data-drupal-selector="node-article-68946-updown-rate-widget-0" action="/article/21/12/linux-apcupsd" method="post" accept-charset="UTF-8">
    <div class="rate-widget-thumbs-up">
    <div class="thumbsup-rating-wrapper rate-disabled" can-edit="false"><div class="form-item js-form-item form-type-radio js-form-type-radio form-item-value js-form-item-value form-disabled">
  <label class="form-item js-form-item form-type-radio js-form-type-radio form-item-value js-form-item-value form-disabled rating-label thumbsup-rating-label thumbsup-rating-label-up vote-pending rate-thumbs-up-btn-up" style="cursor: default;"><input twig-suggestion="rating-input" class="rating-input thumbsup-rating-input form-radio" data-drupal-selector="edit-value-1" disabled="disabled" type="radio" id="edit-value-1" name="value" value="1">
</label>
    </div>
</div><input autocomplete="off" data-drupal-selector="form-5mvsgo9ok5uw6i1etooocfhind273qfzsibkfilego0" type="hidden" name="form_build_id" value="form-5mVSGo9oK5uw6i1eToOOCfHInD273qfzsIbkfilEgO0">
<input data-drupal-selector="edit-node-article-68946-updown-rate-widget-0" type="hidden" name="form_id" value="node_article_68946_updown_rate_widget_0">
<input class="thumbsup-rating-submit button button--primary js-form-submit form-submit" data-drupal-selector="edit-submit" type="submit" id="edit-submit--2" name="op" value="Save" data-once="drupal-ajax">
<div class="vote-result js-form-wrapper form-wrapper" data-drupal-selector="edit-result" id="edit-result"><div class="rate-widget-thumbs-up rate-score">
            51 readers like this.    </div>
</div>
    <div class="rate-score"></div>
  </div>
</form>
</div>
  </div>
<div class="block block-layout-builder block-extra-field-blocknodearticlecontent-moderation-control">    
  </div>
    </div>
  </div>
  <div class="layout layout--onecol">
    <div class="layout__region layout__region--content">
      <div class="block block-layout-builder block-field-blocknodearticlefield-lead-image">
            <div class="field field--name-field-lead-image field--type-entity-reference field--label-hidden field__item"><article class="media media--type-image media--view-mode-caption">    
            <div class="field field--name-field-media-image field--type-image field--label-hidden field__item">  <img loading="lazy" src="https://opensource.com/sites/default/files/lead-images/bulb-light-energy-power-idea.png" width="520" height="292" alt="U.S. makes renewable energy software open source" title="U.S. makes renewable energy software open source">
</div>    
   <div class="field field--name-field-caption field--type-text-long field--label-hidden caption field__item"><span class="caption__byline">Image by: </span><p>Internet Archive Book Images. Modified by Opensource.com. CC BY-SA 4.0</p>
</div>
  </article>
</div>    
  </div>
<div class="block block-layout-builder block-field-blocknodearticlebody">
            <div class="clearfix text-formatted field field--name-body field--type-text-with-summary field--label-hidden field__item"><p>Back in the early days of personal computers, I wrote the IBM training course for the original IBM PC. To complete the course in time for the IBM, ComputerLand, and Sears training, IBM gave me a PC to take home so I could work over evenings and weekends—arguably the first instance of anyone having an IBM PC in their home.</p>
<p>I did this work in Boca Raton, Florida, where the small, local power company was commonly known as "Florida Flicker and Flash," with good reason. The short but frequent power outages caused me to lose my work more than once. Unfortunately, there were no Uninterruptible Power Supply (UPS) systems to keep my PC up and running through these annoying and sometimes destructive incidents.</p>
<p>A UPS keeps a computer running long enough to last through minor power events, such as outages and surges of a few seconds up to as much as 20 or 30 minutes. In the case of these longer outages, the function of the modern UPS is to notify the computer to power down before the UPS runs out of battery power. Otherwise, the sudden loss of power can lead to loss of data.</p>
<p>The computer and UPS communicate through a serial or USB cable. A system service manages the communications and sends appropriate commands to both the UPS and the computer. Windows computers generally use a free version of the software provided by the UPS vendor. However, the apcupsd utility supports Linux, Windows, BSD, Solaris, and macOS, providing consistency across operating systems.</p>
<p>This set of tools supports APC UPS systems and provides varying degrees of support for UPS systems produced by Tripp-Lite, CyberPower, and others. I currently have UPS systems from all three of these manufacturers running on networks for which I have responsibility. I have not found a list of supported UPS systems. Nor is the <a href="http://www.apcupsd.com/" target="_blank">apcupsd documentation</a> helpful on this, and I have seen nothing definitive in any web searches.</p>
<p>Be aware that the "APC" portion of the names of these tools indicates that they were designed for APC UPS systems. Their efficacy on other UPS vendors' systems depends on how closely they follow the APC management interface.</p>
<h2>Install apcupsd on Linux</h2>
<p>Because it is available from the Fedora repository, installation of apcupsd is simple. Issue the following command as root to install apcupsd:</p>
<p><code># dnf -y install apcupsd</code></p>
<p>The following commands start and enable apcupsd so that it will restart after reboots.</p>
<p><code># systemctl start apcupsd ; systemctl enable apcupsd</code></p>
<p>Other distributions also have apcupsd in their repositories.</p>
<h2>Basic usage</h2>
<p>At this point, the apcupsd daemon has been started, so you can interact with it using the <code>apcaccess</code> command. This command without any options generates a status report describing the current state of the UPS.</p>
<pre><code class="language-text" style="overflow-x: auto;">[root@test ~]# apcaccess
APC      : 001,033,0831
DATE     : 2021-11-30 21:08:10 -0500  
HOSTNAME : test.both.org
VERSION  : 3.14.14 (31 May 2016) redhat
UPSNAME  : test.both.org
CABLE    : USB Cable
DRIVER   : USB UPS Driver
UPSMODE  : Stand Alone
STARTTIME: 2021-11-27 13:08:58 -0500  
MODEL    : CP1500PFCLCDa
STATUS   : ONLINE
LINEV    : 120.0 Volts
LOADPCT  : 32.0 Percent
BCHARGE  : 100.0 Percent
TIMELEFT : 22.5 Minutes
MBATTCHG : 5 Percent
MINTIMEL : 3 Minutes
MAXTIME  : 0 Seconds
OUTPUTV  : 120.0 Volts
DWAKE    : -1 Seconds
LOTRANS  : 100.0 Volts
HITRANS  : 139.0 Volts
ALARMDEL : 30 Seconds
NUMXFERS : 2
XONBATT  : 2021-11-30 13:46:03 -0500  
TONBATT  : 0 Seconds
CUMONBATT: 5 Seconds
XOFFBATT : 2021-11-30 13:46:06 -0500  
SELFTEST : NO
STATFLAG : 0x05000008
SERIALNO : CXXLT2001977
NOMINV   : 120 Volts
NOMPOWER : 1000 Watts
END APC  : 2021-11-30 21:08:17 -0500  
[root@test ~]#</code></pre><p>
</p><div class="embedded-callout-menu callout-float-right"><a href="#" class="focusable skip-link skip-link--resources">Skip to content</a>
<div class="view view-related-content-callout view-id-related_content_callout view-display-id-default">
<div class="view-header">
<p>More Linux resources</p>
</div>
<div class="view-content">
<div class="item-list">
<ul><li><a href="https://developers.redhat.com/cheat-sheets/linux-commands-cheat-sheet/?intcmp=70160000000h1jYAAQ&amp;utm_source=intcallout&amp;utm_campaign=linuxcontent">Linux commands cheat sheet</a></li>
<li><a href="https://developers.redhat.com/cheat-sheets/advanced-linux-commands/?intcmp=70160000000h1jYAAQ&amp;utm_source=intcallout&amp;utm_campaign=linuxcontent">Advanced Linux commands cheat sheet</a></li>
<li><a href="https://www.redhat.com/en/services/training/rh024-red-hat-linux-technical-overview?intcmp=70160000000h1jYAAQ&amp;utm_source=intcallout&amp;utm_campaign=linuxcontent">Free online course: RHEL Technical Overview</a></li>
<li><a href="https://opensource.com/downloads/cheat-sheet-networking?intcmp=70160000000h1jYAAQ&amp;utm_source=intcallout&amp;utm_campaign=linuxcontent">Linux networking cheat sheet</a></li>
<li><a href="https://opensource.com/downloads/cheat-sheet-selinux?intcmp=70160000000h1jYAAQ&amp;utm_source=intcallout&amp;utm_campaign=linuxcontent">SELinux cheat sheet</a></li>
<li><a href="https://opensource.com/downloads/linux-common-commands-cheat-sheet?intcmp=70160000000h1jYAAQ&amp;utm_source=intcallout&amp;utm_campaign=linuxcontent">Linux common commands cheat sheet</a></li>
<li><a href="https://opensource.com/resources/what-are-linux-containers?intcmp=70160000000h1jYAAQ&amp;utm_source=intcallout&amp;utm_campaign=linuxcontent">What are Linux containers?</a></li>
<li><a href="https://opensource.com/tags/linux?intcmp=70160000000h1jYAAQ&amp;utm_source=intcallout&amp;utm_campaign=linuxcontent">Our latest Linux articles</a></li>
</ul></div>
</div>
</div>
</div>
<p>In the output above, there are three fields of particular interest for managing battery backup. The load percentage (LOADPCT) indicates how much load is being placed on the UPS. When the unit is plugged in and power is applied, the battery charge (BCHARGE) should be 100%, but it will be lower when external power is removed. The TIMELEFT is the field of most concern. In this example, if power fails, the UPS can run at the current load for 22.5 minutes.</p>
<p>Other items to look at include the CUMONBATT line, which is the cumulative time the UPS has been running on battery. This field accumulates all of the power outage times over multiple events. The TONBATT line is the time for a current ongoing power loss event.</p>
<p>The man page for apcaccess describes the rest of the data items in this output. The displayed data can differ according to the UPS model.</p>
<h2>Managing the UPS</h2>
<p>In the output from the <code>apcaccess </code>command above, the SELFTEST line says <code>NO</code>.&nbsp;This response means that a self-test has not been performed on this UPS since acpupsd was last started. Usually, that would be the time of the last system boot. Self-tests are performed once every seven days on most UPS systems, but you can initiate one using the <code>apctest</code> command.</p>
<p>Unfortunately, the <code>apctest</code> command conflicts with the apcupsd daemon, so you need to stop apcupsd temporarily. Then you can launch apctest, which uses a menu-based interface.</p>
<pre><code class="language-text" style="overflow-x: auto;">[root@myserver ~]# systemctl stop apcupsd 
[root@myserver ~]# apctest 


2021-12-01 06:36:47 apctest 3.14.14 (31 May 2016) redhat 
Checking configuration ... 
sharenet.type = Network &amp; ShareUPS Disabled 
cable.type = USB Cable 
mode.type = USB UPS Driver 
Setting up the port ... 
Doing prep_device() ... 

You are using a USB cable type, so I'm entering USB test mode. 
Hello, this is the apcupsd Cable Test program. 
This part of apctest is for testing USB UPSes. 

Getting UPS capabilities...SUCCESS 

Please select the function you want to perform. 

1)  Test kill UPS power 
2)  Perform self-test 
3)  Read last self-test result 
4)  View/Change battery date 
5)  View manufacturing date 
6)  View/Change alarm behavior 
7)  View/Change sensitivity 
8)  View/Change low transfer voltage 
9)  View/Change high transfer voltage 
10) Perform battery calibration 
11) Test alarm 
12) View/Change self-test interval 
Q) Quit 

Select function number: </code></pre><p><i><b>Warning:</b></i> be careful not to accidentally choose item 1 because that will turn off the UPS and, therefore, the computer.</p>
<p>Enter 2 and press Enter to run a UPS self-test. Note that the menu is displayed again before the self-test has had enough time to complete, so the result is <code>IN PROGRESS</code>. This result is from the CyberPower UPS. The program waited for the self-test to complete on an APC UPS before returning to the menu.</p>
<pre><code class="language-text" style="overflow-x: auto;">&lt;snip&gt;
Select function number: 2


This test instructs the UPS to perform a self-test
operation and reports the result when the test completes.

Clearing previous self test result...CLEARED
Initiating self test...INITIATED
Waiting for test to complete...COMPLETED
Result of last self test: IN PROGRESS

1)  Test kill UPS power
2)  Perform self-test
3)  Read last self-test result
4)  View/Change battery date
5)  View manufacturing date
6)  View/Change alarm behavior
7)  View/Change sensitivity
8)  View/Change low transfer voltage
9)  View/Change high transfer voltage
10) Perform battery calibration
11) Test alarm
12) View/Change self-test interval
 Q) Quit</code></pre><p>The UPS beeps to indicate that the self-test has finished. The specific beep pattern may differ depending upon the UPS vendor and model. My CyberPower CP1500PFCLCDa gives two short beeps. The alarm will not sound if it has been manually silenced.</p>
<p>After the self-test has completed, use menu item 3 to read the result. In this case, my UPS has passed the self-test.</p>
<pre><code class="language-text" style="overflow-x: auto;">Select function number: 3

Result of last self test: PASSED

1)  Test kill UPS power
2)  Perform self-test
3)  Read last self-test result
4)  View/Change battery date
5)  View manufacturing date
6)  View/Change alarm behavior
7)  View/Change sensitivity
8)  View/Change low transfer voltage
9)  View/Change high transfer voltage
10) Perform battery calibration
11) Test alarm
12) View/Change self-test interval
 Q) Quit

Select function number:</code></pre><p>Most of these other menu options do not work on my CyberPower devices, but they do work on APC UPS devices, as expected.</p>
<p>Battery calibration can be used on supported UPS systems if the UPS's estimate of the remaining run time is incorrect. This option disconnects the UPS from main power and runs the computer on battery until it drains to about 10% of its maximum charge. This method enables a more accurate estimate of on-battery run time.</p>
<p>Be sure to restart apcupsd after exiting from the apctest menu.</p>
<h2>Final thoughts</h2>
<p>The apcupsd suite of programs provides easy tools to monitor and manage APC UPS systems, and it works with other vendors' UPS systems to varying degrees. It provides intelligent power incident protection and a managed shutdown if an outage lasts to the edge of the battery charge.</p>
<p>The apcupsd background daemon works with most modern UPS systems and can initiate a power-off sequence on the computer when the UPS battery gets too low. I have found this to be the case for all three vendors for which I have UPS systems. Other functions, those accessible using the apctest program, are problematic. Some of those functions may work, and some may not. It depends upon the make and model of your UPS system.</p>
<p>The most important consideration for me is that the apcupsd software can communicate with the UPS enough to initiate a power-off command to the computer when the UPS battery gets low. The second thing I care about is the information available from the <code>apcaccess</code> command. The rest is simply nice to have.</p>
<p>For those who prefer a GUI interface, both CGI web and GUI interfaces are available in the Fedora repository.</p>
<p>The apcupsd software is mature and stable. Development is limited to fixing bugs. It would be nice to have better support for UPS systems from vendors other than APC. That would require the vendors to cooperate and support the full APC software communications interface.</p>
<p>Support is available on the project's <a href="https://sourceforge.net/projects/apcupsd/" target="_blank">SourceForge page</a> via the mailing lists.</p>
</div>    
  </div>
<div class="block block-layout-builder block-field-blocknodearticlefield-listicle-title">
            <div class="field field--name-field-listicle-title field--type-string field--label-hidden field__item">What to read next</div>    
  </div>
<div class="block block-layout-builder block-field-blocknodearticlefield-tags">
  <div class="field field--name-field-tags field--type-entity-reference field--label-inline clearfix">
    <div class="field__label">Tags</div>
          <div class="field__items">
              <div class="field__item"><a href="/tags/linux" hreflang="en">Linux</a></div>
          <div class="field__item"><a href="/tags/sysadmin" hreflang="en">Sysadmin</a></div>
              </div>
      </div>
  </div>
<div class="views-element-container author-block block block-views block-views-blockauthor-info-author-info">
  <div class="author-block__wrapper">  
      <div><div class="view view-author-info view-id-author_info view-display-id-author_info js-view-dom-id-2573702d360d6640342395b0a0ba1649c158d91a85e1d03b0141fe1b63d5b7bf">      
      <div class="view-content">
          <div class="views-row"><div class="views-field views-field-field-display-name"><div class="field-content"><a href="/users/dboth" hreflang="en">David Both</a></div></div><div class="views-field views-field-field-user-picture"><div class="field-content"><article class="media media--type-image media--view-mode-_50x150">    
            <div class="field field--name-field-media-image field--type-image field--label-hidden field__item">  <img loading="lazy" src="https://opensource.com/sites/default/files/styles/150x150/public/david-crop.jpg?itok=XhteI9qV" width="150" height="150" alt="David Both" class="image-style-_50x150">
</div>    
  </article>
</div></div><div class="views-field views-field-field-user-about"><span class="field-content">David Both is an Open Source Software and GNU/Linux advocate, trainer, writer, and speaker. He has been working with Linux and Open Source Software since 1996 and with computers since 1969. He is a strong proponent of and evangelist for the "Linux Philosophy for System Administrators."</span></div><div class="views-field views-field-nothing"><span class="field-content"><a href="/users/dboth">More about me</a></span></div></div>
    </div>
          </div>
</div>
    </div>
</div>
<div class="views-element-container author-block block block-views block-views-blockauthor-info-block-1">
  <div class="author-block__wrapper plain">
        <div><div class="view view-author-info view-id-author_info view-display-id-block_1 js-view-dom-id-b030ae48dc96236a68e22504c289f9ae012eb947bdcbd084a7062dcd2304994d">
          </div>
</div>
    </div>
</div>
<div class="block block-layout-builder block-field-blocknodearticlefield-default-license">
            <div class="field field--name-field-default-license field--type-list-string field--label-hidden field__item"><a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">
        <img alt="Creative Commons License" src="https://opensource.com/themes/osdc/assets/img/cc-by-sa-4.png" title="This work is licensed under a Creative Commons Attribution-Share Alike 4.0 International License."></a>This work is licensed under a Creative Commons Attribution-Share Alike 4.0 International License.</div>
  </div>
    </div>
  </div>
  </div>
</article>
  </div>
  </div>