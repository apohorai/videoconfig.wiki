[apohorai@pohaarch co]$ lspci -vv -s 19:00.00 | grep Status
	Status: Cap+ 66MHz- UDF- FastB2B- ParErr- DEVSEL=fast >TAbort- <TAbort- <MAbort- >SERR- <PERR- INTx-

https://github.com/gnif/vendor-reset

echo 1 > /sys/bus/pci/devices/0000:19:00.0/remove
echo 1 > /sys/bus/pci/devices/0000:19:00.1/remove
systemctl suspend
sudo echo 1 > /sys/bus/pci/rescan

[root@pohaarch ~]# lspci -vv -s 19:00.00 | grep Status
	Status: Cap+ 66MHz- UDF- FastB2B- ParErr- DEVSEL=fast >TAbort- <TAbort- <MAbort- >SERR- <PERR- INTx-
		Status: D3 NoSoftRst+ PME-Enable+ DSel=0 DScale=0 PME-
