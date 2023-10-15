* ~$ dd if=/dev/\<disk> of=\</path/file.img> bs=8M conv=sync,noerror
* ~# dd if=\</path/file.img> of=/dev/\<disk> bs=8M conv=sync,noerror

* ~$ dd if=/dev/\<disk> bs=8M conv=sync,noerror | gzip -c > \</path/file.img.gz>
* ~# gunzip -c </path/file.img.gz> | dd of=/dev/\<disk> bs=8M conv=sync,noerror
