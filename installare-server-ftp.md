    sudo apt-get install vsftpd

Inserire o commentare le seguenti linee in `/etc/vsftpd.conf`

    write_enable=YES
    chroot_local_user=YES
    allow_writeable_chroot=YES