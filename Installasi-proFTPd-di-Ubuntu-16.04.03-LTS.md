# Install Paket
***

`x@rpl:~$ sudo apt -y install proftpd`, Pilih Installasi **_standalone_**

### Berikut adalah tampilan login ftp akses di Browser dengan mengetik ftp://ip-address/ dengan user yang sudah di tentukan
![FTP Login](https://github.com/moeslimdecoded/ftp/blob/master/ftp1.PNG)

### Dan dibawah ini adalah folder yang hanya dapat dilihat & diakses di file transfer
![Folder Akses](https://github.com/moeslimdecoded/ftp/blob/master/ftp2.PNG)

### Konfigurasi proFTPd di Ubuntu 16.04 LTS
Buka proftpd.conf file konfigurasi dari proftpd
'x@rpl:~$ sudo nano /etc/proftpd/proftpd.conf'

### Membuatkan User
`sudo adduser ftpdata`,  untuk cara membuat user bisa lihat [https://github.com/moeslimdecoded/configration-server/blob/master/add-new-user-ubuntu](add-user)

### Membuat Folder Default untuk Akses
Buat Folder di dalam user `**ftpdata**`, kemudian buat folder lagi di dalam folder `**dataFTP**`
`**ftpdata**` > `dataFTP `> `dataUmum`

### Ubah Default ROOT Akses FTP
Cari baris dibawah ini

![](https://github.com/moeslimdecoded/ftp/blob/master/ftp3.PNG)

kemudian buat password untuk user ftpdata yaitu dengan `sudo passwd proftpd`, kemudian akses melalui aplikasi FTP client maupun Browser dengan mengakses `ftp://ip-address/`