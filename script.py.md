#!/usr/bin/python
stringa1= 'edit "HOST_'
stringa2= "set subnet "
stringa3= "next"

filepath = 'lista.txt'  
with open(filepath) as fp:  
   line = fp.readline()
   cnt = 1
   while line:
       print(stringa1+line[:-2]+'"'+'\n'+stringa2+line[:-2]+'/32'+'\n'+stringa3+'\n')
       line = fp.readline()
       cnt += 1
	   
fp.close()