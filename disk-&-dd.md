# create/restore images
## simple backup/restore
* ~$ dd if=/dev/\<partition> of=\</path/file.img> bs=8M conv=sync,noerror
* ~# dd if=\</path/file.img> of=/dev/\<partition> bs=8M conv=sync,noerror

## compressed backup/restore
* ~$ dd if=/dev/\<partition> bs=8M conv=sync,noerror | gzip -c > \</path/file.img.gz>
* ~# gunzip -c </path/file.img.gz> | dd of=/dev/\<partition> bs=8M conv=sync,noerror

## simple iso
* ~$ dd if=/dev/cdrom of=\<path/file.iso>

## MBR backup/restore
* ~$ dd if=/dev/\<disk> of=\<path/file.mbr> bs=512 count=1
* ~# dd if=\<path/file.mbr> of=/dev/\<disk> bs=512 count=1 # including 66 byte partitions table
* ~# dd if=\<path/file.mbr> of=/dev/\<disk> bs=466 count=1 # excluding 66 byte partitions table

# mount images
* ?? ~# modprobe loop
* ?? ~# mount \</path/file.iso> \</path/mountdir/> -t iso9660 -o loop
* ~# mount \</path/file.img> \</path/mountdir/>