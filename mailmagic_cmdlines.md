# MailMagic commandline examples


### Create empty database in the execution directory
`./MailMagic`


### Create empty database using db path
`./MailMagic -d /User/user/Documents`

Use the -d switch in later examples if necessary for your environment


### Create tables into the database
`./MailMagic -c`


### Create execution log
`./MailMagic -l /User/user/loglog.log`


### Process mails from path (with subdirectory)
`./MailMagic -p /Volumes/Ext_128/Mails -l maillog.txt`


### Sample result screen after mail processing
`Found 3706 mails. Processing ... `

`[********************] - 100.00%`

  `Total: 3706`

  `Found in db: 0`

  `New: 3706`

  `Recoded: 3706`

  `Errors: 0 `


### Find mails with xxxx in any field
`./MailMagic -f "árvíztűrő"`

`Results in from field:`

`Results in to field:`

`Results in subject field:`

`Results in mail body field:`

  `/Volumes/Ext_128/Mails/02412_20160616_151257_Szternák_Barna.eml`


### Find mails with complex expression in any field
`./MailMagic -f "árvíztűrő%fúrógép"`

`Results in from field:`

`Results in to field:`

`Results in subject field:`

`Results in mail body field:`

  `/Volumes/Ext_128/Mails/02412_20160616_151257_Szternák_Barna.eml`


### Find mails with a where clause
`./MailMagic -fw "where mailfrom like '%Szternák%' and simplified like '%árvíztűrő%'"`

`Simplified content:`

`  /Volumes/Ext_128/Mails/02412_20160616_151257_Szternák_Barna.eml`

### Fields to use for fw switch
* mailfrom
* mailto
* mailsent
* mailsubject
* simplified
* filepath

### Get mail content by filename
`./MailMagic -g 02411_20160615_103637_Szternák_Barna.eml`

### Get mails for a defined date or time
`./MailMagic -g 20160615`

`./MailMagic -g 20160615_10`
