<html>
<body>
<!--StartFragment--><h1 id="openssl-certificate-authority-lab-rocky-96-runbook" data-lfile-container="eeca0fa4-0cb3-4292-84f0-9e4fed9dfcc5" data-pm-slice="1 1 []">OpenSSL Certificate Authority Lab — Rocky 9.6 Runbook</h1><p><time data-ts="&quot;2026-10-01&quot;" data-chip="date" class="ldoc-chip" data-atom="date" datetime="2026-10-01">Oct 1, 2026</time> · <span data-atom="mention" data-principal="u_HzO32EEv1THnNMLSnk4ZGw" data-mention-id="u_HzO32EEv1THnNMLSnk4ZGw" class="ldoc-mention">@Juniper</span></p><h2 id="overview">Overview</h2><p>This builds a private Certificate Authority on one Rocky 9.6 VM and uses it to issue a TLS certificate to an Apache web server on a second VM.</p>
  | Host 1 — Web Server | Host 2 — Certificate Authority
-- | -- | --
Example address | 192.168.1.10 | 192.168.1.20
Running now | httpd on HTTP | nothing
Generates | websrv.key, websrv.csr | cakey.pem, cacert.pem
Installs mod_ssl | yes | no
Opens port 443 | yes | no

<h3 id="first-move-for-anything-apache-related">First move for anything Apache-related</h3><pre spellcheck="false" autocorrect="off" autocapitalize="off"><code class="language-bash">journalctl -xeu httpd --no-pager | tail -40</code></pre><!--EndFragment-->
</body>
</html>