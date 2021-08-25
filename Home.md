Welcome to the qemu_kt wiki!

In this page will discuss regarding Qemu examples in image creation from iso and qcow2 conversion ...

Image creation :

$ qemu-img create rhel84.img 20G

$ wget http://calipso.linux.it.umich.edu/pulp/isos/UM/Library/content/dist/rhel8/8/x86_64/baseos/iso/rhel-8.4-x86_64-boot.iso

$ root@amd123:~# qemu-system-x86_64 -boot d -cdrom /home/amd/Downloads/rhel-8.4-x86_64-boot.iso -vnc :1 -m 10096 -hda rhel84.img

..

$$ Open vnc using utils like vncviewer @ '0.0.0.0:1 ' to continue with installation and see

$

$$ After installation .. check image readiness 👍 

$ qemu-system-x86_64 -boot d -vnc :1 -m 10096 -hda rhel84.img

$ If works fine , then convert image from .img format to .qcow2

$  qemu-img convert -f raw -c -O qcow2 rhel84.img rhel84.qcow2

$