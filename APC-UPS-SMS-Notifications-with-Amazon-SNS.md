# Source & Copyright
[https://brendonmatheson.com/2020/03/25/apc-ups-sms-notifications-with-amazon-sns.html](https://brendonmatheson.com/2020/03/25/apc-ups-sms-notifications-with-amazon-sns.html)
<div class="container blog-post" style="padding-bottom: 3em;">
	<div class="row">
		<div class="col-12">
			<h1>APC UPS SMS Notifications with Amazon SNS</h1>
			<p style="color: #999999">Home, Bangkok, Thailand, 2020-03-25 17:43 +0700</p>
			<p>
<a href="/tags/infrastructure.html">#infrastructure</a>
<a href="/tags/automation.html">#automation</a>
<a href="/tags/cloud.html">#cloud</a>
<a href="/tags/aws.html">#aws</a>
</p>
<p><img src="https://brendonmatheson.com/content/hero/windmills/edit.jpg" alt="" class="img-fluid" /><div style="position: absolute; right: 8px; bottom: 8px; color: white; font-size: 8pt;">Photo by <a href="https://unsplash.com/photos/tJ1uvdf68e0" target="_new" style="color: white; text-decoration: underline;">Priscilla Du Preez</a></div>
</p>
			<div class="content">
				<p>The <a href="https://brendonmatheson.com/2020/03/21/automated-remote-host-shutdown-with-apcupsd.html">automated graceful shutdown</a> I setup for the hosts protected by my APC UPS on Sunday is working well - but I decided I want to be notified when there’s a power event.  Building on Amazon Simple Notification Service, I’ve created some simple scripts that notify me both by email and by SMS when the power fails, is restored and when the 10 minute remaining charge threshold has been reached and the hosts are being auto-shutdown.</p>

<p><img src="https://brendonmatheson.com/content/2020/2020-03-25-apc-ups-sms-notifications-with-amazon-sns/IMG_8063.jpg" alt="" class="img-fluid" /></p>

<p>Here’s how I did it:</p>

<h2 id="create-aws-resources">Create AWS Resources</h2>

<p>For this feature I needed the following:</p>

<ul>
  <li>SNS topic to receive the messages</li>
  <li>Subscription to publish to email</li>
  <li>Subscription to publish to SMS</li>
  <li>IAM user with permission to call the <code class="highlighter-rouge">publish</code> API on the topic</li>
</ul>

<p>For any real project you should always define your AWS resources in CloudFormation following the concept of <a href="https://en.wikipedia.org/wiki/Infrastructure_as_code">Infrastructure-as-Code</a>, so I defined all the above resources in a CloudFormation template which you can grab from my GitHub account if you want to build something similar.</p>

<p><a href="https://github.com/brendonmatheson/apcupssns">https://github.com/brendonmatheson/apcupssns</a></p>

<p>I deployed the stack defined by this template using the following command-line:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code>aws cloudformation create-stack <span class="se">\</span>
    <span class="nt">--profile</span> bren@prod <span class="se">\</span>
	<span class="nt">--stack-name</span> <span class="s2">"control-notification"</span> <span class="se">\</span>
	<span class="nt">--template-body</span> file://01-sns-topic.yaml <span class="se">\</span>
    <span class="nt">--capabilities</span> CAPABILITY_NAMED_IAM
</code></pre></div></div>

<p>Note that <code class="highlighter-rouge">bren@prod</code> is a named profile that I had previously defined using <code class="highlighter-rouge">aws configure --profile bren@prod</code>.  I like to use only named profiles and never the default profile so it’s an explicit choice about which account a command is run in.</p>

<p>I actually wrap this command up in a “up” script and also have a corresponding “down” script - this is useful when you’re developing the CloudFormation stack:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="c"># Deploy the stack</span>
./up.sh

<span class="c"># Tear down the stack</span>
./down.sh
</code></pre></div></div>

<p>These scripts are also in the GitHub repo in Bash and PowerShell variants.</p>

<p>Once the stack had deployed I then went into the IAM console and generated a new access key credential for the service user, and copied the access key and secret key into my <a href="https://keepass.info/">password safe</a>.</p>

<p>The CloudFormation stack creates an email subscription which has to be confirmed before it can be used, so I went to my inbox and clicked through the confirmation email that AWS had just sent me.</p>

<p>A good reference in case you want to extend or adapt this template is the KB article <a href="https://aws.amazon.com/premiumsupport/knowledge-center/sqs-sns-subscribe-cloudformation/">How do I create a subscription between my Amazon SQS queue and an Amazon SNS topic in AWS CloudFormation?</a></p>

<h2 id="test-subscriptions">Test Subscriptions</h2>

<p>You can optionally test that the subscriptions work by opening the Topic from the SNS console and hitting the Publish Message button to send a test message.  This should come through to both the email and SMS subscribers.</p>

<p><img src="https://brendonmatheson.com/content/2020/2020-03-25-apc-ups-sms-notifications-with-amazon-sns/publish_message.png" alt="" class="img-fluid" /></p>

<h2 id="define-apcupsd-event-handlers">Define apcupsd Event Handlers</h2>

<p>On my control node, logged in as root, I installed the <a href="https://docs.aws.amazon.com/cli/latest/userguide/install-cliv1.html">AWS CLI v1</a>:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code>pip3 <span class="nb">install </span>awscli <span class="nt">--upgrade</span> <span class="nt">--user</span>

<span class="nb">echo </span><span class="nv">PATH</span><span class="o">=</span><span class="nv">$PATH</span>:/root/.local/bin <span class="o">&gt;&gt;</span> /root/.profile
<span class="nb">.</span> /root/.profile
</code></pre></div></div>

<p>I then defined a named profile for the service user that was created by my CloudFormation template:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code>aws configure <span class="nt">--profile</span><span class="o">=</span>control-notification-service@prod
</code></pre></div></div>

<p>And here entered the access key and secret key from my password safe.</p>

<p>I also installed the boto3 library since I’ll be writing Python scripts to talk to AWS:</p>

<div class="language-bash highlighter-rouge"><div class="highlight"><pre class="highlight"><code>pip3 <span class="nb">install </span>boto3
</code></pre></div></div>

<p>Now as we saw <a href="/2020/03/21/automated-remote-host-shutdown-with-apcupsd.html">last time</a> to define new event handlers we create executable shell scripts in <code class="highlighter-rouge">/etc/apcupsd</code> named after the event.  In this case we want to handle the events <strong>onbattery</strong> and <strong>offbattery</strong>.  These scripts are both identical differing only in the message that is sent.</p>

<p>onbattery:</p>

<div class="language-python highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="c1">#!/usr/bin/env python3
</span>
<span class="kn">import</span> <span class="nn">boto3</span>

<span class="k">print</span><span class="p">(</span><span class="s">"onbattery"</span><span class="p">)</span>

<span class="n">boto3</span><span class="p">.</span><span class="n">setup_default_session</span><span class="p">(</span><span class="n">profile_name</span><span class="o">=</span><span class="s">"control-notification-service@prod"</span><span class="p">)</span>
<span class="n">client</span> <span class="o">=</span> <span class="n">boto3</span><span class="p">.</span><span class="n">client</span><span class="p">(</span><span class="s">"sns"</span><span class="p">)</span>

<span class="n">client</span><span class="p">.</span><span class="n">publish</span><span class="p">(</span>
    <span class="n">TopicArn</span><span class="o">=</span><span class="s">"arn:aws:sns:&lt;myregion&gt;:&lt;myaccountnumber&gt;:control-notification"</span><span class="p">,</span>
    <span class="n">Message</span><span class="o">=</span><span class="s">"Power has failed at home.  Running on battery"</span><span class="p">,</span>
    <span class="n">Subject</span><span class="o">=</span><span class="s">"Power has failed at home.  Running on battery"</span><span class="p">)</span>
</code></pre></div></div>

<p>offbattery:</p>

<div class="language-python highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="c1">#!/usr/bin/env python3
</span>
<span class="kn">import</span> <span class="nn">boto3</span>

<span class="k">print</span><span class="p">(</span><span class="s">"offbattery"</span><span class="p">)</span>

<span class="n">boto3</span><span class="p">.</span><span class="n">setup_default_session</span><span class="p">(</span><span class="n">profile_name</span><span class="o">=</span><span class="s">"control-notification-service@prod"</span><span class="p">)</span>
<span class="n">client</span> <span class="o">=</span> <span class="n">boto3</span><span class="p">.</span><span class="n">client</span><span class="p">(</span><span class="s">"sns"</span><span class="p">)</span>

<span class="n">client</span><span class="p">.</span><span class="n">publish</span><span class="p">(</span>
    <span class="n">TopicArn</span><span class="o">=</span><span class="s">"arn:aws:sns:&lt;myregion&gt;:&lt;myaccountnumber&gt;:control-notification"</span><span class="p">,</span>
    <span class="n">Message</span><span class="o">=</span><span class="s">"Power has been restored at home.  Running on mains"</span><span class="p">,</span>
    <span class="n">Subject</span><span class="o">=</span><span class="s">"Power has been restored at home.  Running on mains"</span><span class="p">)</span>
</code></pre></div></div>

<p>Note replace &lt;myregion&gt; and &lt;myaccountnumber&gt; with your real values if you want to use these scripts.</p>

<p>I also replaced my original doshutdown Bash script with a Python equivalent so that I could also have it send a notification message:</p>

<div class="language-python highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="c1">#!/usr/bin/env python3
</span>
<span class="kn">import</span> <span class="nn">boto3</span>
<span class="kn">import</span> <span class="nn">os</span>

<span class="k">print</span><span class="p">(</span><span class="s">"doshutdown"</span><span class="p">)</span>

<span class="n">boto3</span><span class="p">.</span><span class="n">setup_default_session</span><span class="p">(</span><span class="n">profile_name</span><span class="o">=</span><span class="s">"control-notification-service@prod"</span><span class="p">)</span>
<span class="n">client</span> <span class="o">=</span> <span class="n">boto3</span><span class="p">.</span><span class="n">client</span><span class="p">(</span><span class="s">"sns"</span><span class="p">)</span>

<span class="n">client</span><span class="p">.</span><span class="n">publish</span><span class="p">(</span>
    <span class="n">TopicArn</span><span class="o">=</span><span class="s">"arn:aws:sns:&lt;myregion&gt;:&lt;myaccountnumber&gt;:control-notification"</span><span class="p">,</span>
    <span class="n">Message</span><span class="o">=</span><span class="s">"Performing host shutdown"</span><span class="p">,</span>
    <span class="n">Subject</span><span class="o">=</span><span class="s">"Performing host shutdown"</span><span class="p">)</span>

<span class="n">os</span><span class="p">.</span><span class="n">system</span><span class="p">(</span><span class="s">"ssh shutdownbot@nas </span><span class="se">\"</span><span class="s">sudo /sbin/shutdown -h now</span><span class="se">\"</span><span class="s"> &amp;"</span><span class="p">)</span>

<span class="n">os</span><span class="p">.</span><span class="n">system</span><span class="p">(</span><span class="s">"ssh shutdownbot@backup </span><span class="se">\"</span><span class="s">sudo /sbin/shutdown -h now</span><span class="se">\"</span><span class="s"> &amp;"</span><span class="p">)</span>

<span class="n">os</span><span class="p">.</span><span class="n">system</span><span class="p">(</span><span class="s">"ssh shutdownbot@compute </span><span class="se">\"</span><span class="s">sudo /sbin/shutdown -h now</span><span class="se">\"</span><span class="s"> &amp;"</span><span class="p">)</span>
</code></pre></div></div>

<h2 id="testing">Testing</h2>

<p>I tested all three scripts by invoking them directly from the command-line, then did the big test and pulled and then restored mains power from the UPS to get the failed / restored notifications.  It all worked smoothly!</p>

<h2 id="security">Security</h2>

<p>Two notes on security:</p>

<ul>
  <li>The control-notification-service IAM user account has limited permissions - all it can do is call publish on that one topic so the blast radius for compromise is quite small.</li>
  <li>Storing the credentials for the user in the named profile under the root user on the control node is not ideal but currently I don’t have a better option on my home network such as Hashicorp Vault, so for now this is how it has to be.</li>
</ul>

<h2 id="future-improvement">Future Improvement</h2>

<p>Sending messages from on-prem to SNS requires an Internet connection.  In a power outage my Internet connection <strong>should</strong> stay up because the ADSL router is also powered from the UPS so the “power failed” message should always make it out.  It’s always possible even under normal circumstances for sending to fail in case there’s a transient network error.</p>

<p>If the UPS battery is exhausted, the ADSL router will lose power and the Internet link will be down.  In this case when mains is restored the control node will immediately attempt to dispatch the “power restored” message but this will occur before the ADSL modem and the rest of the network fabric is back up and that message will fail.</p>

<p>A future improvement to make this more robust will be some local buffering of messages so that the control node can retry when sending fails.  This will change the messaging semantics from at-most-once to at-least-once so some deduplicating logic in a Lambda function on the AWS side might also be useful.</p>

<h2 id="conclusion">Conclusion</h2>

<p>Handling power events in my home lab is automated and hands-off but being able to be aware of power events in near real-time is still nice.  Normally I don’t find out about power failures until I get home and realize stuff is off, or try to remote into something.  Knowing that there was a power event will be useful, particularly when I’m trying to connect to my home lab from another location.</p>
			</div>
		</div>
	</div>
