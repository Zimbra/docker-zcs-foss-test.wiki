The following covers all ZCS prerequisites required to run the _SOAP Harness SanityTest_ and _Genesis_ tests.

* [S] Enable Admin access via the Proxy
* [G] Disable max imap/pop3 max error limits.
* [S] Install `zimbra-logger` package
    * **Note:** `zimbra-logger`, if used should be installed on only _one_ mailbox server.  See [this page](https://zimbra.github.io/installguides/latest/multi.html#_install_zimbra_mailbox_services) for details.  Accordingly, we should _not_ deploy this in an HA cluster with stateless mailbox servers.
    * [TODO] Disable tests that rely on `zimbra-logger` being installed.
* [S] Enable `sshd` on mailbox, proxy & mta [MTA added 2018-01-16]
* [S] Enable `zimbra-spell` on mailbox node [Added 2018-01-16]
* [G,S] `STAF` must be installed and configured on the following service nodes:
    * Mailbox
    * MTA
    * Proxy
    * LDAP
* [S] Allow unauthenticated PINGs on mailbox
* [S,G?] Require `America/Los_Angeles` Timezone config
* [S,G] Enable local mail delivery
* [S] Run `zmupdateauthkeys` on the following service nodes (updated 2018-02-01)
    * proxy
    * mailbox
    * mta
* [S] If necessary, update `/etc/resolv.conf`
    * Ensure `localhost` is mapped to `127.0.0.1`
    * [TODO] Validate this. It does not seem correct.
* [G] `admin` account password must be `test123`
* [G] Disable setting that prevents users from writing to current terminal device
* [G] Symlink `/usr/bin/env` -> `bin/env`
* [G] Currently Genesis requires that the `zmhostname` of the Proxy service be the _same as_ the default domain name
* [S] [TODO] Investigate best way to enable SOAP test harness test `GenCSRRequest_sanity.xml`

### Admin access via the Proxy

On proxy:

    sudo -i -u zimbra /opt/zimbra/libexec/zmproxyconfig -e -w -C -H ${ZIMBRA_HOST_NAME}

### Disable max imap/pop3 max error limits

On mailbox:

    sudo -i -u zimbra zmlocalconfig -e imap_max_consecutive_error=0 pop3_max_consecutive_error=0

### sshd

    apt-get install openssh-server
    service ssh start

### STAF
#### Installation

    # ************************************************************************
    # Install STAF to /usr/local/staf
    #
    # Add the STAF libraries to the END of the list of places where libraries are searched
    # Some of the libraries included with STAF are wonky and will bork normal commands
    # if they are loaded first.
    # ************************************************************************
    RUN curl -L -o /tmp/staf-setup.bin 'http://downloads.sourceforge.net/project/staf/staf/V3.4.26/STAF3426-setup-linux-amd64-NoJVM.bin' && \
        chmod +x /tmp/staf-setup.bin && \
        /tmp/staf-setup.bin -i silent \
           -DACCEPT_LICENSE=1 \
           -DCHOSEN_INSTALL_SET=Custom \
           -DCHOSEN_INSTALL_FEATURE_LIST=STAF,ExtSvcs,Langs,Codepage && \
        rm /tmp/staf-setup.bin && \
        echo /usr/local/staf/lib > /etc/ld.so.conf.d/zzz-staf.conf && \
        ldconfig

#### Startup

    export PATH=/usr/local/staf/bin:$PATH
    # NOTE: will see this error if you are watching the logs:
    #       STAFProcess::processMonitorThread: Error opening /dev/tty, errno: 6
    # That is OK. See: http://staf.sourceforge.net/current2x/STAFFAQ.htm#d0e332
    /usr/local/staf/startSTAFProc.sh >/opt/zimbra/log/staf.log 2>&1 &
    sleep ${SLEEP_SECS}
    STAF local service add service LOG LIBRARY STAFLog
    STAF local TRUST SET MACHINE '*' LEVEL 5

### Allow unauthenticated PINGs on mailbox

    sudo -i -u zimbra zmlocalconfig -e allow_unauthed_ping=true
    sudo -i -u zimbra zmmailboxdctl restart

### Require `America/Los_Angeles` Timezone config
    TZDATA_AREA=US
    TZDATA_ZONE=Pacific
    TIME_ZONE_ID=America/Los_Angeles

    rm -f /etc/timezone /etc/localtime
    echo "tzdata tzdata/Areas select ${TZDATA_AREA}" > /tmp/tzdata.txt
    echo "tzdata tzdata/Zones/${TZDATA_AREA} select ${TZDATA_ZONE}" >> /tmp/tzdata.txt
    export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && \
        debconf-set-selections /tmp/tzdata.txt && \
        sudo dpkg-reconfigure -f noninteractive tzdata

    zmprov mc default zimbraPrefTimeZoneId $TIME_ZONE_ID

### Enable local mail delivery

    zmprov mcf zimbraMtaLmtpHostLookup native

### Disable setting that prevents users from writing to current terminal device

    sed -i.bak 's/^mesg/# mesg/' /root/.profile

### Symlink `/usr/bin/env` -> `bin/env`

    ln -s /usr/bin/env /bin/env




