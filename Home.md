# Analysis Configuration Kit, v1.1.4
This kit contains basic set of activities which are recommended for the configuration and address missing links phase. This kit is a starter kit and it is not self-sufficient. The approach is to capitalized and formalized the different setup we should perform on various module of the CAST AIP in order to get easier a good configuration and be enable to get some transaction and cross technology resolution.  

## What is new in this kit? 
	* New API configured in Environment profile to reduce false links in DLM (A for annotation and P for Parametrization):
		* Analysis Configuration Kit - Guava 18.0 add-on (+ 4A)
		* Analysis Configuration Kit - Jackson 2.0 add-on (+ 30A)
		* Analysis Configuration Kit - Lombok add-on (+ 1A)
		* Analysis Configuration Kit - Spring Boot add-on (+ 13A)
		* Analysis Configuration Kit - Spring Security add-on (+ 4A)
		* Analysis Configuration Kit - XStream add-on (+ 4A)
	</releaseNotes>

## What this extension contains?

### Environment Profile: New API configured in Environment profile to reduce false links in DLM (A for annotation and P for Parametrization):

* Analysis Configuration Kit - Logger Log4j 2 (52P - 4A)
* Analysis Configuration Kit - Logger Apache commons logging (12P)
* Analysis Configuration Kit - Logger ATG (20P)
* Analysis Configuration Kit - Logger Avalon Escalibur (79P)
* Analysis Configuration Kit - Logger Camel (16P)
* Analysis Configuration Kit - Logger Eclipse (15P)
* Analysis Configuration Kit - Logger java.util.logging (19P)
* Analysis Configuration Kit - Logger JBOSS (40 P)
* Analysis Configuration Kit - Logger JBOSS Seam 2.2.2 (12 P)
* Analysis Configuration Kit - Logger jnlp (4 P)
* Analysis Configuration Kit - Logger Krysalis (10 P)
* Analysis Configuration Kit - Logger Monolog (8 P)
* Analysis Configuration Kit - Logger SLF4J (38 P)
* Analysis Configuration Kit - Logger Plexus (15 P)
* Analysis Configuration Kit - Logger Mortbay (5 P)
* Analysis Configuration Kit - Logger Weblogic (40 P)
* Analysis Configuration Kit - Logger xwork2 (12 P)
* Analysis Configuration Kit - Bean Validation API (18A)
* Analysis Configuration Kit - EasyMock (3A)
* Analysis Configuration Kit - JAX-WS (5A)
* Analysis Configuration Kit - JAXB (29A)
* Analysis Configuration Kit - jBehave (3A)
* Analysis Configuration Kit - JSE org.w3c.dom (9P)
* Analysis Configuration Kit - JUnit annotations to ignore (12A)
* Analysis Configuration Kit - Lombok (15A)
* Analysis Configuration Kit - MeltingPot (11A)
* Analysis Configuration Kit - Mokito (4A)
* Analysis Configuration Kit - PowerMock (9A)
* Analysis Configuration Kit - Spring Framework 3.x add-on (35P - 16A)
* Analysis Configuration Kit - TestNG (6A)
* Analysis Configuration Kit - Logger Spring (10 P)
* Analysis Configuration Kit - Logger Owasp (12 P)
* Analysis Configuration Kit - Unit Test Unitils (7A)
* Analysis Configuration Kit - XStream (11A)
* Analysis Configuration Kit - Guava 18.0 add-on (4A)
* Analysis Configuration Kit - Jackson 2.0 add-on (30A)
* Analysis Configuration Kit - Spring Boot add-on (13A)
* Analysis Configuration Kit - Spring Security add-on (4A)

### Scripts
* Script to keep server up to date in term of extension.
* Script to keep a local/mngt/central up to date in term of extension already uploaded by the above script.

### Advanced JCL with the below setup

Launcher
* ICI86P1 (Procedure): BR Launcher Utility

CTS Utilities
* CTSDEU: Erase Data
* CTSMAIL: Email or WTO
* CTSSYNC: Support 3495/3494 Devices
* CTSPMTST: Validate Pattern Definitions
* CTSTAPER: Test CA 1 Operating System Intercepts and Functions
* CTSVDBU: VSAM Database
* CTSVDBBK: Support the Tape Agent Database
* CTSXLIST: Export Virtual Volumes onto Physical Volumes

CA Dynam
* DYNCOMM: Support CA Dynam/T Interface Queue Processing
* DYNEXTRA: Build the Database Extract for DYNSYNC
* DYNFORMT: Format CA 1 CA Dynam/T Interface Queues
* DYNRELSE: Release CA Dynam/T Interface Queues
* DYNSYNC: Synchronize the CA Dynam/T Databases
* DYNUPDTE: Update the CA Dynam/T Databases

TMS
* TMSAGGR: Maintain Data Set Name Blocks
* TMSAUDEX: Extract TMC Audit Data
* TMSAUDIT: Analyze TMC Activity
* TMSBINQ: Print Volume, DSNB and CA 1 Control Records
* TMSBLDVR: Build TMC Volume Ranges Table
* TMSCKDTM: Verify Packed Fields in the TMC
* TMSCKLVL: Print and Verify Maintenance Levels of Resident Tape Processing Modules
* TMSCLEAN: List Scratch, Clean and Scratch Inventory Volumes
* TMSCLNOA: Clean and Mark Out-of-Area
* TMSCONVR: Convert Sequential Data Sets
* TMSCOPY: Back Up/Restore the TMC and Audit Data Set
* TMSCTLG: Remove Tapes from Catalog Control
* TMSCYCLE: Remove Tapes from Cycle Control
* TMSDATA: Produce TMS Sequential Data Sets
* TMSDELET: Activate, Deactivate TMC Volume Records
* TMSDISP: Perform Batch Auxiliary Disposition Processing
* TMSEXPDT: Reset Expiration Dates in the TMC
* TMSFORMT: Format, Extend the TMC and Audit Data Set
* TMSFVSN: Initialize DSNBs with Beginning Volume for Data Set
* TMSGRW: Produce Customized Reports on TMC and Audit Records
* TMSIDATA: Build a TMC from VSAM or Operating System Catalog Listing (EXTENTS)
* TMSINIT: Activate, Deactivate CA 1
* TMSINITD: Analyze hlq.CTAPOPTN Scratch Pool Management Members
* TMSLBLPR: Process External Tape Labels
* TMSMERGE: Merge TMC Data
* TMSMULV: Construct Multivolume Pointers for TMC Volume Records
* TMSOSCAT: Report on TMC/Operating System Catalog Discrepancies
* TMSPTRS: Maintain Multivolume, Multi-Data Set Chains
* TMSPULL: Produce Library Pull and Setup Lists
* TMSREMOV: Remove TMC Volume Records
* TMSRINIT: TMC EXTEND MONITOR
* TMSSMF: Recover Tape Activity from SMF Data
* TMSSMSUP: Update TMC With SMS Management Classes
* TMSSPLIT: Select Data from the TMC for Use by TMSMERGE
* TMSSTATS: Report Active System Options
* TMSTPNIT: Initialize Tape Volumes
* TMSTPPRO: Process Tape Volume Header Label Information
* TMSUDSNB: Apply Batch Updates to DSNB/Control Records
* TMSUNCAT: Uncatalog Tape Data Sets
* TMSUPDTE: Apply Batch Updates to TMC Volume Records
* TMSVMEDT: Validate the Vault Pattern Description Data Set
* TMSVMUPD: Update the TMC for Vault Management
* TMSVMVLT: Process the Vault Pattern Description Data Set and TMC Records
* TMSXTEND: Dynamic TMC Extend Process Control Program
* TMSPNIT, TMSPRTRS, TMSLSEQ1, TMSFUTR, TMSDELTA, TMSCSEQ1, TMSBSEQ1: Other TMS utilities

TSM
* TSMSUMDR: TSO / MON Performance Management - CA Product
* TSMDRVR: TSO / MON Performance Management - CA Product
* TSMPRMS: TSO / MON Performance Management - CA Product
* TSMJCL: TSO / MON Performance Management - CA Product
* TSMLIB: TSO / MON Performance Management - CA Product

MQ
* MQARCLOG, MQCLRDEL, MQDLQMON, MQMLOAD, MQMUNLD: MQ utilities

SAS
* SAS, SASHOST, SASSBCLP, SASSBEND, SASSBSTR, SASSDSCI, SASSJJCL, SASSTRLR, SASXA1: SAS utilities

Other file manipulation utilities
* IEHPROGM: Deleting and renaming datasets; catalog or uncatalog datasets other than VSAM
* IEHCOMPR: Compares data in sequential datasets.
* IERRCO00: This is a powerful IBM utility used to copy, sort or merge datasets.
* DFSORT: This is a powerful IBM utility used to copy, sort or merge datasets.
* SYNCSORT: Used to copy, merge or sort datasets with a high performance
* EQQEVPGM: Issue the TSO commands for Tivoli Workload Scheduler for z/OS in batch
* IEBGENER: Called by Procedure
* IEBPTPCH: Prints or punches records from a sequential or partitioned dataset.
* IEBISAM: Unloads, loads, copies and prints ISAM datasets.
* IEBUPDTE: Incorporates changes to sequential or partitioned datasets.
* IEBCOMPR: Compares records in sequential or partitioned data sets.
* IEBIMAGE: Manipulates several types of definitions (AKA images) for the IBM 3800
* IEBEDIT: Used to copy selected parts of a JCL.
* L0E0INIT: Initialize and Reinitialize CA 1
* GIMSMP: SMP/E cataloged procedure
* FDRDSF, FDRCPK, ERBRMFPP, EQQYCAIN, EQQYLTOP, EQQBATCH: 
* DFHSTUP: Statistics utility program
* DFHJUP: Processes CICS journal data in MVS system logger log streams
* FASTVSAM: Manage VSAM files with FASTVSAM by SEA. FASTVSAM transparently replaces IDCAMS REPRO, EXPORT and IMPORT commands
* PKUNZIP, PKZIP: Compress utilities
* FTPJSF: Transfer Utility

## In what situation should you install this extension?
This Kit represent an intermediate stage of CAST methodology or technology, not yet in the product, not yet in the official documentation, not yet in the common practices. I do recommend to use systematically to operate CAST technology at best and serve our customers. This Kit has by definition a limited life-time: content of this Kit is supposed to move in standard product, in standard documentation, or in standard practices.

## Configuration Kit Support versions
Some configuration are available in this extension for:
* CAST AIP 8.1.x
* CAST AIP 8.2.x 

## Function Point, Quality and Sizing support

This extension provides the following support:
   * Function Points (transactions): a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
   * Quality and Sizing: a green tick indicates that CAST can measure size and that a minimum set of Quality Rules exist

## CAST AIP compatibility

### This extension is compatible with:
CAST AIP >8.1.x to CAST AIP 8.2

### Supported DBMS servers
Only on CSS 

## Bug Fix List
* None so far

## Download and installation instructions

Please see:  [Extension Link Installation](http://doc.castsoftware.com/display/DOCEXT/Extension+download+and+installation)
