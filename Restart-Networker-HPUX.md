### Restart Networker HPUX


* **STOP/STATUS NW:**

<pre><code>root@serverhpux-HPUX-2017 # /sbin/init.d/networker stop</code></pre>

<pre><code>root@serverhpux-HPUX-2017 # ps -ef | grep -i networker  
    root 19111 17751  1 01:15:37 pts/0     0:00 grep -i networker</code></pre>

* **START NW:**

<pre><code>root@serverhpux-HPUX-2017 # /sbin/init.d/networker start
Starting nsrexecd</code></pre>

* **STATUS NW:**

<pre><code>root@serverhpux-HPUX-2017 # ps -ef | grep -i networker   
    root 19216     1  2 01:15:53 ?         0:00 /opt/networker/bin/nsrexecd
    root 19270 17751  0 01:16:00 pts/0     0:00 grep -i networker
root@serverhpux-HPUX-2017 #</code></pre>

Done!