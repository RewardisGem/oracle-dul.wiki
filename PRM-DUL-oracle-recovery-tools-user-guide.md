Overview
 
oracle-dul-prm is an enterprise-level Oracle database recovery tool, which can extract and restore database datafile from Oracle 9i, 10g, 11g, 12c directly without any SQL execution on Oracle database instances. ParnassusData Recovery Manager is a Java-based green software without any installation. Download it, and click to run.
 
PRM adopts the convenient GUI for any command (as shown in Picture1). There is no need to learn additional scripts or master any skill in Oracle data structure. It is all integrated in Recovery Wizard of the tool.

![](http://7xqnta.com2.z0.glb.qiniucdn.com/wp-content/uploads/2014/12/PRM-DUL1.png)


Why PRM is necessary?
Isn’t RMAN enough for ORACLE database recovery? Why do the users need PRM for Oracle recovery? You may ask.
In the growing IT systems within enterprises, database size is expanding geometrically. Oracle DBAs are facing the problems that disks are insufficient for full backup, and tape storages take much more time than usual expectation.
 
 
“For Database, backup 1st” is the first lesson for DBAs, however, the fact is that: disk space for backup is not sufficient, new storage device is still on the way, and even the backup does not actually work in the process of data recovery.
 
 
In order to solve the above problems, PD Recovery Manager, based on its understanding of the data structure within Oracle DB and core startup process, can not only solve cases such as system tablespace lost without any backup, data dictionary table misoperation, and database unable to be opened caused by inconsistent data dictionary due to power outages, but also restore data from Truncated/Deleted business data tables.
 
 
No matter you are a professional DBA or new fish in Oracle world, you can master this user-friendly tool immediately. PRM is easy to install and use. You don’t need to have any deep Oracle knowledge or skills in scripts. All you need to do is to click-by-click and you will finish all recovery processes.
 
 
Comparing the traditional recovery tool Oracle DUL, which is an Oracle internal tool and only for Oracle employee usage, PRM can be used by any     kind of IT professionals or geeks. It greatly shortens the failure time from database failure to complete data recovery, and cuts down the total cost of   enterprise.
 
 
There are 2 ways for data recovery by PRM:
By traditional way, data has to be extracted to text file and then inserted to a new DB by SQLLDR tools, which takes double time and occupies double storage size.
 
 
Another way that we strongly recommend for you is to use the unique data bridge feature of ParnassusData Recovery Manager. It can extract data from original source database and then insert into new destination database without any inter-media. This is a truly time and storage saver.
 
 
Oracle ASM is becoming popular in enterprise database implementation, due to its advantage in high performance, cluster support, and convenient management. However, for many IT professionals, ASM is a black box. Once the data structure of certain Disk Group in ASM is corrupted so that the Disk Group cannot be mounted, which means that all data is locked in ASM. In this circumstance without PRM, only senior Oracle experts can manually patch ASM internal structure, but it is too expensive and time-consuming for normal Oracle users.
 
 
 
PRM now can support two kinds of ASM data recovery：
 
 
Once Disk Group cannot be mounted, PRM can read metadata, and clone ASM file from Disk Group.
Once Disk Group cannot be mounted, PRM can read ASM file and extract data, which supports both traditional data export and data bridge.
 
PRM-DUL  Software Introduction
ParnassusData Recovery Manager (PRM) was based on Java development, which ensured that PRM can run across platforms. No matter AIX, Solaris, HPUNIX, Red-Hat, Oracle Linux, SUSE, or Window, It can be run  smoothly. Whether AIX, Solaris, HPUX and other Unix platforms, Redhat, Oracle Linux, SUSE and other Linux platforms, or Windows can run PRM directly.
 
 
OS & Platform that PRM Supports：
 
 
 
Platform Name	Supported
AIX POWER	ü
Solaris Sparc	ü
Solaris X86	ü
Linux X86	ü
Linux X86-64	ü
HPUX	ü
MacOS	ü
 
 
Database Version that PRM Supports:
 
 
ORACLE DATABASE VERSION	Supported
Oracle 7	û
Oracle 8	û
Oracle 8i	û
Oracle 9i	ü
Oracle 10g	ü
Oracle 11g	ü
Oracle 12c	ü
 
 
 
 
Considering some old servers run early OS like AIX 4.3, on which the latest JD cannot be installed. Any platforms that can run JDS 1.4 can run PRM.
 
 
In addition, Oracle 10g database is integrated with JDK 1.4, and 11g with JDK 1.5. Therefore, users can run PRM directly without any JDK updates or installation.
 
 
For users who needs JDK 1.4, please download from below link:
http://www.oracle.com/technetwork/java/javasebusiness/downloads/java-a rchive-downloads-javase14-419411.html
 
 
For less bug and performance purpose, ParnassusData strongly recommend users to use Open JDK on Linux.
 

 
The minimum JAVA software environment for PRM is JDK 1.4. Parnassus Data strongly recommends you to run it on JDK 1.6, since JDK 1.4, it has greatly improved performance on JAVA procedure.
Therefore, the recovery speed of PRM under JDK 1.6 is faster than JDK 1.4.
 
 
 
PRM hardware requirement:
 
 
CPU	At least 800 MHZ
Memory	At least 512 MB
Disk	At least 50 MB
 
 
PRM recommended hardware configuration:
 
 
CPU	2.0 GHZ
Memory	2 GB
Disk	2 GB
 
 
 
Languages that PRM Supports:
 
 
 
 
Language	Character Set	Encoding
Simplified/Traditional Chinese	 
 
ZHS16GBK
 
 
GBK
Simplified/Traditional Chinese	 
 
ZHS16DBCS
 
 
CP935
Simplified/Traditional Chinese	 
 
ZHT16BIG5
 
 
BIG5
Simplified/Traditional Chinese	 
 
ZHT16DBCS
 
 
CP937
Simplified/Traditional Chinese	 
 
ZHT16HKSCS
 
 
CP950
 
 
Simplified/Traditional Chinese	 
 
ZHS16CGB231280
 
 
GB2312
Simplified/Traditional Chinese	 
 
ZHS32GB18030
 
 
GB18030
Japanese	JA16SJIS	SJIS
Japanese	JA16EUC	EUC_JP
Japanese	JA16DBCS	CP939
Korean	KO16MSWIN949	MS649
Korean	KO16KSC5601	EUC_KR
Korean	KO16DBCS	CP933
French	WE8MSWIN1252	CP1252
French	WE8ISO8859P15	ISO8859_15
French	WE8PC850	CP850
French	WE8EBCDIC1148	CP1148
French	WE8ISO8859P1	ISO8859_1
French	WE8PC863	CP863
French	WE8EBCDIC1047	CP1047
French	WE8EBCDIC1147	CP1147
Deutsch	WE8MSWIN1252	CP1252
Deutsch	WE8ISO8859P15	ISO8859_15
Deutsch	WE8PC850	CP850
Deutsch	WE8EBCDIC1141	CP1141
Deutsch	WE8ISO8859P1	ISO8859_1
Deutsch	WE8EBCDIC1148	CP1148
Italian	WE8MSWIN1252	CP1252
Italian	WE8ISO8859P15	ISO8859_15
Italian	WE8PC850	CP850
Italian	WE8EBCDIC1144	CP1144
Thai	TH8TISASCII	CP874
Thai	TH8TISEBCDIC	TIS620
Arabic	AR8MSWIN1256	CP1256
Arabic	AR8ISO8859P6	ISO8859_6
Arabic	AR8ADOS720	CP864
Spanish	WE8MSWIN1252	CP1252
Spanish	WE8ISO8859P1	ISO8859_1
 
 
Spanish	WE8PC850	CP850
Spanish	WE8EBCDIC1047	CP1047
Portuguese	WE8MSWIN1252	CP1252
Portuguese	WE8ISO8859P1	ISO8859_1
Portuguese	WE8PC850	CP850
Portuguese	WE8EBCDIC1047	CP1047
Portuguese	WE8ISO8859P15	ISO8859_15
Portuguese	WE8PC860	CP860
 
 
 
Features that PRM supports:
 
 
Features	Supported
Cluster Table	YES
Inline or out-of-line LOBS, different chunk version and size, LOB partition	YES
Heap            table,           partitioned            or non-partitioned	YES
Partition and Non-partition	YES
Table With chained rows ,migrated rows, intra-block  chaining	YES
Bigfile Tablespace	YES
ASM Automatic Storage Management 10g,11g,12c,diskgroups  are dismounted	YES
ASM      11g    Variable Extent Size	YES
IOT, partitioned or non-partitioned	YES(Future)
Basic Compressed Heap table	YES(Future)
Advanced Compressed Heap Table	NO
Exudates HCC Heap Table	NO
Encrypted Heap Table	NO
Table with Virtual Column	NO
 
 
 
Attention: for virtual column、11g optimized default column, data export has no problem, but it may lose the corresponding column. These two are new features after 11g with less users.
 
 
 
 
Data type that PRM supports:
 
 
Data Type	Supported
BFILE	No
Binary XML	No
BINARY_DOUBLE	Yes
BINARY_FLOAT	Yes
BLOB	Yes
CHAR	Yes
CLOB and NCLOB	Yes
Collections (including VARRAYS and nested tables)	No
Date	Yes
INTERVAL DAY TO SECOND	Yes
INTERVAL YEAR TO MONTH	Yes
LOBs stored as SecureFiles	Future
LONG	Yes
LONG RAW	Yes
Multimedia data types (including Spatial, Image, and Oracle Text)	No
NCHAR	Yes
Number	Yes
NVARCHAR2	Yes
RAW	Yes
ROWID, UROWID	Yes
TIMESTAMP	Yes
TIMESTAMP WITH LOCAL TIMEZONE	Yes
TIMESTAMP WITH TIMEZONE	Yes
User-defined types	No
VARCHAR2 and VARCHAR	Yes
XMLType stored as CLOB	No
XMLType stored as Object Relational	No
 
 
 
Support for ASM by PRM:
 
 
 
 
Function	Supported
Directly extract Table data from ASM	YES
Directly copy datafile from ASM	YES
Repair ASM metadata	YES
Draw ASM Structure by  GUI	Future
 
PRM installation and start-up
It is not necessary to install PRM since it is a Java-based green software. Users simply need to extract the ZIP package and click to RUN.
 
unzip        prm_latest.zip
ParnassusData recommends you to run PRM with command line, from which you can get more diagnostic information.
 
 
Starting method under Windows:
 
 
Make sure you have installed JDK correctly and add JAVA to environment variable.
Double click ‘prm.bat’ under the folder.