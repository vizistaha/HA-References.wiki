# Source & Copyright
[https://www.apalrd.net/posts/2022/cluster_qdevice/](https://www.apalrd.net/posts/2022/cluster_qdevice/)

<div class="post">
  <h1 class="post-title">
    <a href="https://www.apalrd.net/posts/2022/cluster_qdevice/">Small Proxmox Cluster Tips and Tricks, and QDevices</a></h1>
  <div class="post-meta">
      <span class="post-date">
        2022-04-14</span></div>
    <div class="post-content"><div>
        <p>So you want to turn your one or two Proxmox nodes into a small Proxmox cluster? What do you need to know about quorum, especially as it pertains to really small clusters of 2 and 3 nodes? In this video, I go over the different ways to stabilize a 2-node cluster for high availability, the storage requirements for high available VMs, installing a QDevice using a Raspberry Pi, and if you even need one. I also talk about how a QDevice might not help you as much as you think in a 3 node cluster.</p>
<p>This is part of the <a href="/projects/2022/cluster/">Hyper-Converged Cluster Megaproject</a>.</p>
<h2 id="video">Video<a href="#video" class="hanchor" arialabel="Anchor">⌗</a> </h2>
<p>Most of the content is in video form. If you’d like to reference any commands to install the QDevice, scroll down below.
<a href="https://youtu.be/TXFYTQKYlno"><img src="thumbnail.png" alt="Video Thumbnail"></a></p>
<h2 id="installing-a-qdevice-on-a-rasperry-pi">Installing a QDevice on a Rasperry Pi<a href="#installing-a-qdevice-on-a-rasperry-pi" class="hanchor" arialabel="Anchor">⌗</a> </h2>
<p>Here are the instructions for installing a QDevice, in case you would like to copy commands.</p>
<p>First, for Proxmox to be able to configure the Pi, it will log in over SSH with the root password. So, we need to set a root password, and temporarily enable SSH login as root with a password.</p>
<p>To set the password, use <code>sudo passwd root</code>. Then, edit <code>/etc/ssh/sshd_config</code> until you find the key <code>#PermitRootLogin</code> and change that line to <code>PermitRootLogin yes</code>. Restart the ssh server using <code>sudo systemctl restart sshd</code>.</p>
<p>Next, we need to install the QDevice daemon. Make sure the Pi is up to date with <code>sudo apt update &amp;&amp; sudo apt upgrade -y</code>, then install the daemon itself:</p>
<div class="highlight"><div class="code-toolbar"><pre tabindex="0" style="color:#f8f8f2;background-color:#272822;-moz-tab-size:4;-o-tab-size:4;tab-size:4;" class=" language-bash"><code class=" language-bash" data-lang="bash"><span class="token function">sudo</span> <span class="token function">apt</span> <span class="token function">install</span> corosync-qnetd corosync-qdevice
</code></pre><div class="toolbar"><div class="toolbar-item"><button class="copy-to-clipboard-button" type="button" data-copy-state="copy"><span>Copy</span></button></div></div></div></div><p>At this point, the Pi is ready to go, now move over to Proxmox.</p>
<p>We now need to install QDevice support onto all nodes of the cluster. From the Shell tab for each node, first run package updates (<code>apt update</code>, you may need to setup the pve-no-subscription repo if you haven’t already) then install qdevice with <code>apt install corosync-qdevice</code>. Repeat for each node in your cluster.</p>
<p>Finally, we can add the QDevice to the cluster. From any node in the cluster, run the pvecm command to add your node. It needs the IP address of the node here. <code>-f</code> forces it to overwrite any existing configuration.</p>
<div class="highlight"><div class="code-toolbar"><pre tabindex="0" style="color:#f8f8f2;background-color:#272822;-moz-tab-size:4;-o-tab-size:4;tab-size:4;" class=" language-bash"><code class=" language-bash" data-lang="bash">pvecm qdevice setup <span class="token operator">&lt;</span>ip<span class="token operator">&gt;</span> -f
</code></pre><div class="toolbar"><div class="toolbar-item"><button class="copy-to-clipboard-button" type="button" data-copy-state="copy"><span>Copy</span></button></div></div></div></div><p>It will then ask you to accept the SSH fingerprint and for the root password of the raspberry pi. Then, it should do its magic, and the QDevice will be setup.</p>
<p>The QDevice won’t show up anywhere in the GUI. To check that it’s working, use <code>pvecm status</code> and it will display the QDevice under <code>Membership Information</code>, and under <code>Votequorum Information</code> it will show the total number of votes and the number required for quorum. The <code>QDevice</code> flag should also be listed under <code>Flags</code>.</p>
      </div></div>
<div class="pagination">
    <div class="pagination__title">
        <span class="pagination__title-h">read other posts</span>
        <hr>
    </div>
</div>
</div>