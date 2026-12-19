---
title: Tech:Dealing with outages
---

This page describes how to handle certain types of outages.

## Overloaded database server 

An overloaded database server causes PHP worker exhaustion, which slows down uncached requests to all wikis the farm and results in a lot of 502 errors.

When this happens, icinga will log errors like the following after a short time:
```
PROBLEM - mw161 MediaWiki Rendering on mw161 is CRITICAL: HTTP CRITICAL: HTTP/1.1 502 Bad Gateway - 5857 bytes in 0.011 second response time
PROBLEM - mw183 MediaWiki Rendering on mw183 is CRITICAL: CRITICAL - Socket timeout after 10 seconds
PROBLEM - cp161 HTTP 4xx/5xx ERROR Rate on cp161 is CRITICAL: CRITICAL - NGINX Error Rate is 94%
PROBLEM - mw192 HTTPS on mw192 is CRITICAL: HTTP CRITICAL - Invalid HTTP response received from host on port 443: cURL returned 28 - Operation timed out after 10006 milliseconds with 0 bytes received
PROBLEM - mw182 HTTPS on mw182 is CRITICAL: HTTP CRITICAL - Invalid HTTP response received from host on port 443: HTTP/2 502
```

### 1 - Identify the problematic server 

By looking at [https://monitoring.wikitide.net/search?q=db](https://monitoring.wikitide.net/search?q=db), you can quickly identify which database server is overloaded.

### 2 - Dump a process list (ops only) 

If you have access to the database server (so if you're in the `ops` group) and want to investigate the cause of the outage before fixing the issues (which is usually worth it in the long run), run the following commands:

```shell
sudo su
mariadb -e "SHOW FULL PROCESSLIST;" > "proclist_$(date +%Y%m%d_%H%M%S).txt"
```

This will dump a processlist into a file in the current folder.

### 3 - Depool the database cluster 

First of all, identify the cluster name of the current database server. As of May 2026, we have the following clusters:

| + Database clusters (production) |
| Server | Cluster |
| --- | --- |
| db151 | c1 |
| db161 | c2 |
| db171 | c3 |
| db181 | c4 |

Now, SSH into mwtask181 (or whatever the current canary server is) and run `sudo -u mwdeploy nano /srv/mediawiki-staging/config/LocalSettings.php`. Navigate to the line that looks like `wgDatabaseClustersMaintenance = [];`. As of December 2026, this is line 59, but it changes regularly.

You can also try this one-liner to get to the correct line:
```bash
sudo -u mwdeploy bash -c 'line=$(grep -n '\''\$wgDatabaseClustersMaintenance ='\'' /srv/mediawiki-staging/config/LocalSettings.php | cut -d: -f1 | head -n1); nano +${line:-1} /srv/mediawiki-staging/config/LocalSettings.php'
```

Now, add the problematic cluster to the array. Example for db161/c2:

```php
$wgDatabaseClustersMaintenance = ['c2'];
```
Make sure the syntax is valid.

Save and close nano and deploy the local change by running `mwdeploy --config --servers=all --force`. The `--force` parameter is required because canary checks would likely fail due to the worker exhaustion.

Now that you've depooled the cluster, the farm should recover (except for all wikis on the cluster, which will be unavailable while it's depooled) and the load on the database server should quickly drop.

### 4. Investigate the issue 

#### If you have a process list 

Take a look at the process list you dumped earlier. Often times, there is one wiki which is occupying the vast majority of the processes ([example](https://issue-tracker.miraheze.org/P589), requires access to acl*security).

#### Without a process list 

(TODO)

### 5. Mitigate the issue 

(TODO)

### 6. Repool the database cluster 

Once you have implemented a temporary or permanent fix, you should repool the database cluster to restore the availability of its wikis. To do this, edit the line defining `$wgDatabaseClustersMaintenance`, as described in step 3, and change it to the following:

```php
$wgDatabaseClustersMaintenance = [];
```
Once again, make sure the syntax is valid, as the entire farm will be taken down otherwise.

Save and close nano and deploy the local change by running `mwdeploy --config --servers=all`.

After this, it's important to monitor the load on the database server. You can do this through [Tech:Grafana](/tech-docs/techgrafana) or by running `htop` on the database server. If the load increases above 10 or 15, you can usually assume that the problem wasn't fixed. When you notice this, generate another process list if possible and depool the server again to avoid a farm-wide outage.

## Excessive network requests 

If too many requests (e.g. from scrapers) hit the server at the same time, it may cause an outage by overloading the database. Although database unavailability is the symptom, the root cause is the excessive requests which should be stopped at Cloudflare's level.

Due to the sensitive nature of the subject, information is only available on [Google Docs](https://docs.google.com/document/d/1P3aN4f9y-YCjsCnuFPK6OoTIFGEWaFbzvdLxddvSf7s) which is viewable by anyone with a Foundation account.

## Categories

* [Category:Technology guidelines and guides](https://meta.miraheze.org/wiki/Category:Technology_guidelines_and_guides)

----
**[Go to Source &rarr;](https://meta.miraheze.org/wiki/Tech:Dealing_with_outages)**