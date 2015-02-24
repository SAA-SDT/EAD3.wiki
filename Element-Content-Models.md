
# EAD3 SCHEMA DOCUMENTATION #
## Element Content Models ##
        
###abbr<a name="abbr"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [abstract](#abstract)
  * [addressline](#addressline)
  * [archref](#archref)
  * [author](#author)
  * [bibref](#bibref)
  * [citation](#citation)
  * [container](#container)
  * [conventiondeclaration](#conventiondeclaration)
  * [date](#date)
  * [datesingle](#datesingle)
  * [didnote](#didnote)
  * [dimensions](#dimensions)
  * [edition](#edition)
  * [emph](#emph)
  * [entry](#entry)
  * [event](#event)
  * [fromdate](#fromdate)
  * [head](#head)
  * [head01](#head01)
  * [head02](#head02)
  * [head03](#head03)
  * [item](#item)
  * [label](#label)
  * [localtypedeclaration](#localtypedeclaration)
  * [materialspec](#materialspec)
  * [num](#num)
  * [p](#p)
  * [part](#part)
  * [physdesc](#physdesc)
  * [physfacet](#physfacet)
  * [physloc](#physloc)
  * [publisher](#publisher)
  * [quote](#quote)
  * [ref](#ref)
  * [sponsor](#sponsor)
  * [subtitle](#subtitle)
  * [titleproper](#titleproper)
  * [todate](#todate)
  * [unitdate](#unitdate)
  * [unitid](#unitid)
  * [unittitle](#unittitle)

###abstract<a name="abstract"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref | persname | corpname | famname | geogname | name | occupation | subject | genreform | function | title | date | footnote | num | quote )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)
  * [persname](#persname)
  * [corpname](#corpname)
  * [famname](#famname)
  * [geogname](#geogname)
  * [name](#name)
  * [occupation](#occupation)
  * [subject](#subject)
  * [genreform](#genreform)
  * [function](#function)
  * [title](#title)
  * [date](#date)
  * [footnote](#footnote)
  * [num](#num)
  * [quote](#quote)

**May be contained in**

  * [did](#did)

###accessrestrict<a name="accessrestrict"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | accessrestrict )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [accessrestrict](#accessrestrict)

**May be contained in**

  * [accessrestrict](#accessrestrict)
  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)

###accruals<a name="accruals"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | accruals )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [accruals](#accruals)

**May be contained in**

  * [accruals](#accruals)
  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)

###acqinfo<a name="acqinfo"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | acqinfo )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [acqinfo](#acqinfo)

**May be contained in**

  * [acqinfo](#acqinfo)
  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)

###address<a name="address"/>
**Content Model:** 
<code>( addressline )+</code>

**May contain**

  * [addressline](#addressline)

**May be contained in**

  * [publicationstmt](#publicationstmt)
  * [repository](#repository)

###addressline<a name="addressline"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [address](#address)

###agencycode<a name="agencycode"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [maintenanceagency](#maintenanceagency)

###agencyname<a name="agencyname"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [maintenanceagency](#maintenanceagency)

###agent<a name="agent"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [maintenanceevent](#maintenanceevent)

###agenttype<a name="agenttype"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [maintenanceevent](#maintenanceevent)

###altformavail<a name="altformavail"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | altformavail )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [altformavail](#altformavail)

**May be contained in**

  * [altformavail](#altformavail)
  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)

###appraisal<a name="appraisal"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | appraisal )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [appraisal](#appraisal)

**May be contained in**

  * [appraisal](#appraisal)
  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)

###archdesc<a name="archdesc"/>
**Content Model:** 
<code>( did, ( accessrestrict | accruals | acqinfo | altformavail | appraisal | arrangement | bibliography | bioghist | controlaccess | custodhist | fileplan | index | legalstatus | odd | originalsloc | otherfindaid | phystech | prefercite | processinfo | relatedmaterial | relations | scopecontent | separatedmaterial | userestrict | dsc )* )</code>

**May contain**

  * [did](#did)
  * [accessrestrict](#accessrestrict)
  * [accruals](#accruals)
  * [acqinfo](#acqinfo)
  * [altformavail](#altformavail)
  * [appraisal](#appraisal)
  * [arrangement](#arrangement)
  * [bibliography](#bibliography)
  * [bioghist](#bioghist)
  * [controlaccess](#controlaccess)
  * [custodhist](#custodhist)
  * [fileplan](#fileplan)
  * [index](#index)
  * [legalstatus](#legalstatus)
  * [odd](#odd)
  * [originalsloc](#originalsloc)
  * [otherfindaid](#otherfindaid)
  * [phystech](#phystech)
  * [prefercite](#prefercite)
  * [processinfo](#processinfo)
  * [relatedmaterial](#relatedmaterial)
  * [relations](#relations)
  * [scopecontent](#scopecontent)
  * [separatedmaterial](#separatedmaterial)
  * [userestrict](#userestrict)
  * [dsc](#dsc)

**May be contained in**

  * [ead](#ead)

###archref<a name="archref"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref | persname | corpname | famname | geogname | name | occupation | subject | genreform | function | title | date | footnote | num | quote )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)
  * [persname](#persname)
  * [corpname](#corpname)
  * [famname](#famname)
  * [geogname](#geogname)
  * [name](#name)
  * [occupation](#occupation)
  * [subject](#subject)
  * [genreform](#genreform)
  * [function](#function)
  * [title](#title)
  * [date](#date)
  * [footnote](#footnote)
  * [num](#num)
  * [quote](#quote)

**May be contained in**

  * [bibliography](#bibliography)
  * [otherfindaid](#otherfindaid)
  * [relatedmaterial](#relatedmaterial)
  * [separatedmaterial](#separatedmaterial)

###arrangement<a name="arrangement"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | arrangement )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [arrangement](#arrangement)

**May be contained in**

  * [archdesc](#archdesc)
  * [arrangement](#arrangement)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)

###author<a name="author"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [titlestmt](#titlestmt)

###bibliography<a name="bibliography"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | bibliography | archref | bibref )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [bibliography](#bibliography)
  * [archref](#archref)
  * [bibref](#bibref)

**May be contained in**

  * [archdesc](#archdesc)
  * [bibliography](#bibliography)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)

###bibref<a name="bibref"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref | persname | corpname | famname | geogname | name | occupation | subject | genreform | function | title | date | footnote | num | quote )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)
  * [persname](#persname)
  * [corpname](#corpname)
  * [famname](#famname)
  * [geogname](#geogname)
  * [name](#name)
  * [occupation](#occupation)
  * [subject](#subject)
  * [genreform](#genreform)
  * [function](#function)
  * [title](#title)
  * [date](#date)
  * [footnote](#footnote)
  * [num](#num)
  * [quote](#quote)

**May be contained in**

  * [bibliography](#bibliography)
  * [otherfindaid](#otherfindaid)
  * [relatedmaterial](#relatedmaterial)
  * [separatedmaterial](#separatedmaterial)

###bioghist<a name="bioghist"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | bioghist )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [bioghist](#bioghist)

**May be contained in**

  * [archdesc](#archdesc)
  * [bioghist](#bioghist)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)

###blockquote<a name="blockquote"/>
**Content Model:** 
<code>( chronlist | list | table | p )+</code>

**May contain**

  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [p](#p)

**May be contained in**

  * [accessrestrict](#accessrestrict)
  * [accruals](#accruals)
  * [acqinfo](#acqinfo)
  * [altformavail](#altformavail)
  * [appraisal](#appraisal)
  * [arrangement](#arrangement)
  * [bibliography](#bibliography)
  * [bioghist](#bioghist)
  * [controlaccess](#controlaccess)
  * [controlnote](#controlnote)
  * [custodhist](#custodhist)
  * [dsc](#dsc)
  * [fileplan](#fileplan)
  * [footnote](#footnote)
  * [index](#index)
  * [legalstatus](#legalstatus)
  * [odd](#odd)
  * [originalsloc](#originalsloc)
  * [otherfindaid](#otherfindaid)
  * [phystech](#phystech)
  * [prefercite](#prefercite)
  * [processinfo](#processinfo)
  * [relatedmaterial](#relatedmaterial)
  * [scopecontent](#scopecontent)
  * [separatedmaterial](#separatedmaterial)
  * [userestrict](#userestrict)

###c<a name="c"/>
**Content Model:** 
<code>( ( head?, did, ( accessrestrict | accruals | acqinfo | altformavail | appraisal | arrangement | bibliography | bioghist | controlaccess | custodhist | fileplan | index | legalstatus | odd | originalsloc | otherfindaid | phystech | prefercite | processinfo | relatedmaterial | relations | scopecontent | separatedmaterial | userestrict )* ), ( thead?, c+ )* )</code>

**May contain**

  * [head](#head)
  * [did](#did)
  * [accessrestrict](#accessrestrict)
  * [accruals](#accruals)
  * [acqinfo](#acqinfo)
  * [altformavail](#altformavail)
  * [appraisal](#appraisal)
  * [arrangement](#arrangement)
  * [bibliography](#bibliography)
  * [bioghist](#bioghist)
  * [controlaccess](#controlaccess)
  * [custodhist](#custodhist)
  * [fileplan](#fileplan)
  * [index](#index)
  * [legalstatus](#legalstatus)
  * [odd](#odd)
  * [originalsloc](#originalsloc)
  * [otherfindaid](#otherfindaid)
  * [phystech](#phystech)
  * [prefercite](#prefercite)
  * [processinfo](#processinfo)
  * [relatedmaterial](#relatedmaterial)
  * [relations](#relations)
  * [scopecontent](#scopecontent)
  * [separatedmaterial](#separatedmaterial)
  * [userestrict](#userestrict)
  * [thead](#thead)
  * [c](#c)

**May be contained in**

  * [c](#c)
  * [dsc](#dsc)

###c01<a name="c01"/>
**Content Model:** 
<code>( ( head?, did, ( accessrestrict | accruals | acqinfo | altformavail | appraisal | arrangement | bibliography | bioghist | controlaccess | custodhist | fileplan | index | legalstatus | odd | originalsloc | otherfindaid | phystech | prefercite | processinfo | relatedmaterial | relations | scopecontent | separatedmaterial | userestrict )* ), ( thead?, c02+ )* )</code>

**May contain**

  * [head](#head)
  * [did](#did)
  * [accessrestrict](#accessrestrict)
  * [accruals](#accruals)
  * [acqinfo](#acqinfo)
  * [altformavail](#altformavail)
  * [appraisal](#appraisal)
  * [arrangement](#arrangement)
  * [bibliography](#bibliography)
  * [bioghist](#bioghist)
  * [controlaccess](#controlaccess)
  * [custodhist](#custodhist)
  * [fileplan](#fileplan)
  * [index](#index)
  * [legalstatus](#legalstatus)
  * [odd](#odd)
  * [originalsloc](#originalsloc)
  * [otherfindaid](#otherfindaid)
  * [phystech](#phystech)
  * [prefercite](#prefercite)
  * [processinfo](#processinfo)
  * [relatedmaterial](#relatedmaterial)
  * [relations](#relations)
  * [scopecontent](#scopecontent)
  * [separatedmaterial](#separatedmaterial)
  * [userestrict](#userestrict)
  * [thead](#thead)
  * [c02](#c02)

**May be contained in**

  * [dsc](#dsc)

###c02<a name="c02"/>
**Content Model:** 
<code>( ( head?, did, ( accessrestrict | accruals | acqinfo | altformavail | appraisal | arrangement | bibliography | bioghist | controlaccess | custodhist | fileplan | index | legalstatus | odd | originalsloc | otherfindaid | phystech | prefercite | processinfo | relatedmaterial | relations | scopecontent | separatedmaterial | userestrict )* ), ( thead?, c03+ )* )</code>

**May contain**

  * [head](#head)
  * [did](#did)
  * [accessrestrict](#accessrestrict)
  * [accruals](#accruals)
  * [acqinfo](#acqinfo)
  * [altformavail](#altformavail)
  * [appraisal](#appraisal)
  * [arrangement](#arrangement)
  * [bibliography](#bibliography)
  * [bioghist](#bioghist)
  * [controlaccess](#controlaccess)
  * [custodhist](#custodhist)
  * [fileplan](#fileplan)
  * [index](#index)
  * [legalstatus](#legalstatus)
  * [odd](#odd)
  * [originalsloc](#originalsloc)
  * [otherfindaid](#otherfindaid)
  * [phystech](#phystech)
  * [prefercite](#prefercite)
  * [processinfo](#processinfo)
  * [relatedmaterial](#relatedmaterial)
  * [relations](#relations)
  * [scopecontent](#scopecontent)
  * [separatedmaterial](#separatedmaterial)
  * [userestrict](#userestrict)
  * [thead](#thead)
  * [c03](#c03)

**May be contained in**

  * [c01](#c01)

###c03<a name="c03"/>
**Content Model:** 
<code>( ( head?, did, ( accessrestrict | accruals | acqinfo | altformavail | appraisal | arrangement | bibliography | bioghist | controlaccess | custodhist | fileplan | index | legalstatus | odd | originalsloc | otherfindaid | phystech | prefercite | processinfo | relatedmaterial | relations | scopecontent | separatedmaterial | userestrict )* ), ( thead?, c04+ )* )</code>

**May contain**

  * [head](#head)
  * [did](#did)
  * [accessrestrict](#accessrestrict)
  * [accruals](#accruals)
  * [acqinfo](#acqinfo)
  * [altformavail](#altformavail)
  * [appraisal](#appraisal)
  * [arrangement](#arrangement)
  * [bibliography](#bibliography)
  * [bioghist](#bioghist)
  * [controlaccess](#controlaccess)
  * [custodhist](#custodhist)
  * [fileplan](#fileplan)
  * [index](#index)
  * [legalstatus](#legalstatus)
  * [odd](#odd)
  * [originalsloc](#originalsloc)
  * [otherfindaid](#otherfindaid)
  * [phystech](#phystech)
  * [prefercite](#prefercite)
  * [processinfo](#processinfo)
  * [relatedmaterial](#relatedmaterial)
  * [relations](#relations)
  * [scopecontent](#scopecontent)
  * [separatedmaterial](#separatedmaterial)
  * [userestrict](#userestrict)
  * [thead](#thead)
  * [c04](#c04)

**May be contained in**

  * [c02](#c02)

###c04<a name="c04"/>
**Content Model:** 
<code>( ( head?, did, ( accessrestrict | accruals | acqinfo | altformavail | appraisal | arrangement | bibliography | bioghist | controlaccess | custodhist | fileplan | index | legalstatus | odd | originalsloc | otherfindaid | phystech | prefercite | processinfo | relatedmaterial | relations | scopecontent | separatedmaterial | userestrict )* ), ( thead?, c05+ )* )</code>

**May contain**

  * [head](#head)
  * [did](#did)
  * [accessrestrict](#accessrestrict)
  * [accruals](#accruals)
  * [acqinfo](#acqinfo)
  * [altformavail](#altformavail)
  * [appraisal](#appraisal)
  * [arrangement](#arrangement)
  * [bibliography](#bibliography)
  * [bioghist](#bioghist)
  * [controlaccess](#controlaccess)
  * [custodhist](#custodhist)
  * [fileplan](#fileplan)
  * [index](#index)
  * [legalstatus](#legalstatus)
  * [odd](#odd)
  * [originalsloc](#originalsloc)
  * [otherfindaid](#otherfindaid)
  * [phystech](#phystech)
  * [prefercite](#prefercite)
  * [processinfo](#processinfo)
  * [relatedmaterial](#relatedmaterial)
  * [relations](#relations)
  * [scopecontent](#scopecontent)
  * [separatedmaterial](#separatedmaterial)
  * [userestrict](#userestrict)
  * [thead](#thead)
  * [c05](#c05)

**May be contained in**

  * [c03](#c03)

###c05<a name="c05"/>
**Content Model:** 
<code>( ( head?, did, ( accessrestrict | accruals | acqinfo | altformavail | appraisal | arrangement | bibliography | bioghist | controlaccess | custodhist | fileplan | index | legalstatus | odd | originalsloc | otherfindaid | phystech | prefercite | processinfo | relatedmaterial | relations | scopecontent | separatedmaterial | userestrict )* ), ( thead?, c06+ )* )</code>

**May contain**

  * [head](#head)
  * [did](#did)
  * [accessrestrict](#accessrestrict)
  * [accruals](#accruals)
  * [acqinfo](#acqinfo)
  * [altformavail](#altformavail)
  * [appraisal](#appraisal)
  * [arrangement](#arrangement)
  * [bibliography](#bibliography)
  * [bioghist](#bioghist)
  * [controlaccess](#controlaccess)
  * [custodhist](#custodhist)
  * [fileplan](#fileplan)
  * [index](#index)
  * [legalstatus](#legalstatus)
  * [odd](#odd)
  * [originalsloc](#originalsloc)
  * [otherfindaid](#otherfindaid)
  * [phystech](#phystech)
  * [prefercite](#prefercite)
  * [processinfo](#processinfo)
  * [relatedmaterial](#relatedmaterial)
  * [relations](#relations)
  * [scopecontent](#scopecontent)
  * [separatedmaterial](#separatedmaterial)
  * [userestrict](#userestrict)
  * [thead](#thead)
  * [c06](#c06)

**May be contained in**

  * [c04](#c04)

###c06<a name="c06"/>
**Content Model:** 
<code>( ( head?, did, ( accessrestrict | accruals | acqinfo | altformavail | appraisal | arrangement | bibliography | bioghist | controlaccess | custodhist | fileplan | index | legalstatus | odd | originalsloc | otherfindaid | phystech | prefercite | processinfo | relatedmaterial | relations | scopecontent | separatedmaterial | userestrict )* ), ( thead?, c07+ )* )</code>

**May contain**

  * [head](#head)
  * [did](#did)
  * [accessrestrict](#accessrestrict)
  * [accruals](#accruals)
  * [acqinfo](#acqinfo)
  * [altformavail](#altformavail)
  * [appraisal](#appraisal)
  * [arrangement](#arrangement)
  * [bibliography](#bibliography)
  * [bioghist](#bioghist)
  * [controlaccess](#controlaccess)
  * [custodhist](#custodhist)
  * [fileplan](#fileplan)
  * [index](#index)
  * [legalstatus](#legalstatus)
  * [odd](#odd)
  * [originalsloc](#originalsloc)
  * [otherfindaid](#otherfindaid)
  * [phystech](#phystech)
  * [prefercite](#prefercite)
  * [processinfo](#processinfo)
  * [relatedmaterial](#relatedmaterial)
  * [relations](#relations)
  * [scopecontent](#scopecontent)
  * [separatedmaterial](#separatedmaterial)
  * [userestrict](#userestrict)
  * [thead](#thead)
  * [c07](#c07)

**May be contained in**

  * [c05](#c05)

###c07<a name="c07"/>
**Content Model:** 
<code>( ( head?, did, ( accessrestrict | accruals | acqinfo | altformavail | appraisal | arrangement | bibliography | bioghist | controlaccess | custodhist | fileplan | index | legalstatus | odd | originalsloc | otherfindaid | phystech | prefercite | processinfo | relatedmaterial | relations | scopecontent | separatedmaterial | userestrict )* ), ( thead?, c08+ )* )</code>

**May contain**

  * [head](#head)
  * [did](#did)
  * [accessrestrict](#accessrestrict)
  * [accruals](#accruals)
  * [acqinfo](#acqinfo)
  * [altformavail](#altformavail)
  * [appraisal](#appraisal)
  * [arrangement](#arrangement)
  * [bibliography](#bibliography)
  * [bioghist](#bioghist)
  * [controlaccess](#controlaccess)
  * [custodhist](#custodhist)
  * [fileplan](#fileplan)
  * [index](#index)
  * [legalstatus](#legalstatus)
  * [odd](#odd)
  * [originalsloc](#originalsloc)
  * [otherfindaid](#otherfindaid)
  * [phystech](#phystech)
  * [prefercite](#prefercite)
  * [processinfo](#processinfo)
  * [relatedmaterial](#relatedmaterial)
  * [relations](#relations)
  * [scopecontent](#scopecontent)
  * [separatedmaterial](#separatedmaterial)
  * [userestrict](#userestrict)
  * [thead](#thead)
  * [c08](#c08)

**May be contained in**

  * [c06](#c06)

###c08<a name="c08"/>
**Content Model:** 
<code>( ( head?, did, ( accessrestrict | accruals | acqinfo | altformavail | appraisal | arrangement | bibliography | bioghist | controlaccess | custodhist | fileplan | index | legalstatus | odd | originalsloc | otherfindaid | phystech | prefercite | processinfo | relatedmaterial | relations | scopecontent | separatedmaterial | userestrict )* ), ( thead?, c09* )* )</code>

**May contain**

  * [head](#head)
  * [did](#did)
  * [accessrestrict](#accessrestrict)
  * [accruals](#accruals)
  * [acqinfo](#acqinfo)
  * [altformavail](#altformavail)
  * [appraisal](#appraisal)
  * [arrangement](#arrangement)
  * [bibliography](#bibliography)
  * [bioghist](#bioghist)
  * [controlaccess](#controlaccess)
  * [custodhist](#custodhist)
  * [fileplan](#fileplan)
  * [index](#index)
  * [legalstatus](#legalstatus)
  * [odd](#odd)
  * [originalsloc](#originalsloc)
  * [otherfindaid](#otherfindaid)
  * [phystech](#phystech)
  * [prefercite](#prefercite)
  * [processinfo](#processinfo)
  * [relatedmaterial](#relatedmaterial)
  * [relations](#relations)
  * [scopecontent](#scopecontent)
  * [separatedmaterial](#separatedmaterial)
  * [userestrict](#userestrict)
  * [thead](#thead)
  * [c09](#c09)

**May be contained in**

  * [c07](#c07)

###c09<a name="c09"/>
**Content Model:** 
<code>( ( head?, did, ( accessrestrict | accruals | acqinfo | altformavail | appraisal | arrangement | bibliography | bioghist | controlaccess | custodhist | fileplan | index | legalstatus | odd | originalsloc | otherfindaid | phystech | prefercite | processinfo | relatedmaterial | relations | scopecontent | separatedmaterial | userestrict )* ), ( thead?, c10+ )* )</code>

**May contain**

  * [head](#head)
  * [did](#did)
  * [accessrestrict](#accessrestrict)
  * [accruals](#accruals)
  * [acqinfo](#acqinfo)
  * [altformavail](#altformavail)
  * [appraisal](#appraisal)
  * [arrangement](#arrangement)
  * [bibliography](#bibliography)
  * [bioghist](#bioghist)
  * [controlaccess](#controlaccess)
  * [custodhist](#custodhist)
  * [fileplan](#fileplan)
  * [index](#index)
  * [legalstatus](#legalstatus)
  * [odd](#odd)
  * [originalsloc](#originalsloc)
  * [otherfindaid](#otherfindaid)
  * [phystech](#phystech)
  * [prefercite](#prefercite)
  * [processinfo](#processinfo)
  * [relatedmaterial](#relatedmaterial)
  * [relations](#relations)
  * [scopecontent](#scopecontent)
  * [separatedmaterial](#separatedmaterial)
  * [userestrict](#userestrict)
  * [thead](#thead)
  * [c10](#c10)

**May be contained in**

  * [c08](#c08)

###c10<a name="c10"/>
**Content Model:** 
<code>( ( head?, did, ( accessrestrict | accruals | acqinfo | altformavail | appraisal | arrangement | bibliography | bioghist | controlaccess | custodhist | fileplan | index | legalstatus | odd | originalsloc | otherfindaid | phystech | prefercite | processinfo | relatedmaterial | relations | scopecontent | separatedmaterial | userestrict )* ), ( thead?, c11+ )* )</code>

**May contain**

  * [head](#head)
  * [did](#did)
  * [accessrestrict](#accessrestrict)
  * [accruals](#accruals)
  * [acqinfo](#acqinfo)
  * [altformavail](#altformavail)
  * [appraisal](#appraisal)
  * [arrangement](#arrangement)
  * [bibliography](#bibliography)
  * [bioghist](#bioghist)
  * [controlaccess](#controlaccess)
  * [custodhist](#custodhist)
  * [fileplan](#fileplan)
  * [index](#index)
  * [legalstatus](#legalstatus)
  * [odd](#odd)
  * [originalsloc](#originalsloc)
  * [otherfindaid](#otherfindaid)
  * [phystech](#phystech)
  * [prefercite](#prefercite)
  * [processinfo](#processinfo)
  * [relatedmaterial](#relatedmaterial)
  * [relations](#relations)
  * [scopecontent](#scopecontent)
  * [separatedmaterial](#separatedmaterial)
  * [userestrict](#userestrict)
  * [thead](#thead)
  * [c11](#c11)

**May be contained in**

  * [c09](#c09)

###c11<a name="c11"/>
**Content Model:** 
<code>( ( head?, did, ( accessrestrict | accruals | acqinfo | altformavail | appraisal | arrangement | bibliography | bioghist | controlaccess | custodhist | fileplan | index | legalstatus | odd | originalsloc | otherfindaid | phystech | prefercite | processinfo | relatedmaterial | relations | scopecontent | separatedmaterial | userestrict )* ), ( thead?, c12+ )* )</code>

**May contain**

  * [head](#head)
  * [did](#did)
  * [accessrestrict](#accessrestrict)
  * [accruals](#accruals)
  * [acqinfo](#acqinfo)
  * [altformavail](#altformavail)
  * [appraisal](#appraisal)
  * [arrangement](#arrangement)
  * [bibliography](#bibliography)
  * [bioghist](#bioghist)
  * [controlaccess](#controlaccess)
  * [custodhist](#custodhist)
  * [fileplan](#fileplan)
  * [index](#index)
  * [legalstatus](#legalstatus)
  * [odd](#odd)
  * [originalsloc](#originalsloc)
  * [otherfindaid](#otherfindaid)
  * [phystech](#phystech)
  * [prefercite](#prefercite)
  * [processinfo](#processinfo)
  * [relatedmaterial](#relatedmaterial)
  * [relations](#relations)
  * [scopecontent](#scopecontent)
  * [separatedmaterial](#separatedmaterial)
  * [userestrict](#userestrict)
  * [thead](#thead)
  * [c12](#c12)

**May be contained in**

  * [c10](#c10)

###c12<a name="c12"/>
**Content Model:** 
<code>( head?, did, ( accessrestrict | accruals | acqinfo | altformavail | appraisal | arrangement | bibliography | bioghist | controlaccess | custodhist | fileplan | index | legalstatus | odd | originalsloc | otherfindaid | phystech | prefercite | processinfo | relatedmaterial | relations | scopecontent | separatedmaterial | userestrict )* )</code>

**May contain**

  * [head](#head)
  * [did](#did)
  * [accessrestrict](#accessrestrict)
  * [accruals](#accruals)
  * [acqinfo](#acqinfo)
  * [altformavail](#altformavail)
  * [appraisal](#appraisal)
  * [arrangement](#arrangement)
  * [bibliography](#bibliography)
  * [bioghist](#bioghist)
  * [controlaccess](#controlaccess)
  * [custodhist](#custodhist)
  * [fileplan](#fileplan)
  * [index](#index)
  * [legalstatus](#legalstatus)
  * [odd](#odd)
  * [originalsloc](#originalsloc)
  * [otherfindaid](#otherfindaid)
  * [phystech](#phystech)
  * [prefercite](#prefercite)
  * [processinfo](#processinfo)
  * [relatedmaterial](#relatedmaterial)
  * [relations](#relations)
  * [scopecontent](#scopecontent)
  * [separatedmaterial](#separatedmaterial)
  * [userestrict](#userestrict)

**May be contained in**

  * [c11](#c11)

###chronitem<a name="chronitem"/>
**Content Model:** 
<code>( ( datesingle | daterange | dateset ), ( ( geogname?, event ) | chronitemset+ ) )</code>

**May contain**

  * [datesingle](#datesingle)
  * [daterange](#daterange)
  * [dateset](#dateset)
  * [geogname](#geogname)
  * [event](#event)
  * [chronitemset](#chronitemset)

**May be contained in**

  * [chronlist](#chronlist)

###chronitemset<a name="chronitemset"/>
**Content Model:** 
<code>( geogname*, event+ )</code>

**May contain**

  * [geogname](#geogname)
  * [event](#event)

**May be contained in**

  * [chronitem](#chronitem)

###chronlist<a name="chronlist"/>
**Content Model:** 
<code>( head?, listhead?, chronitem+ )</code>

**May contain**

  * [head](#head)
  * [listhead](#listhead)
  * [chronitem](#chronitem)

**May be contained in**

  * [accessrestrict](#accessrestrict)
  * [accruals](#accruals)
  * [acqinfo](#acqinfo)
  * [altformavail](#altformavail)
  * [appraisal](#appraisal)
  * [arrangement](#arrangement)
  * [bibliography](#bibliography)
  * [bioghist](#bioghist)
  * [blockquote](#blockquote)
  * [controlaccess](#controlaccess)
  * [controlnote](#controlnote)
  * [custodhist](#custodhist)
  * [dsc](#dsc)
  * [fileplan](#fileplan)
  * [footnote](#footnote)
  * [index](#index)
  * [legalstatus](#legalstatus)
  * [odd](#odd)
  * [originalsloc](#originalsloc)
  * [otherfindaid](#otherfindaid)
  * [phystech](#phystech)
  * [prefercite](#prefercite)
  * [processinfo](#processinfo)
  * [relatedmaterial](#relatedmaterial)
  * [scopecontent](#scopecontent)
  * [separatedmaterial](#separatedmaterial)
  * [userestrict](#userestrict)

###citation<a name="citation"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [conventiondeclaration](#conventiondeclaration)
  * [localtypedeclaration](#localtypedeclaration)

###colspec<a name="colspec"/>
**Content Model:** 
<code>EMPTY</code>

**May contain**


**May be contained in**

  * [tgroup](#tgroup)

###container<a name="container"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [did](#did)

###control<a name="control"/>
**Content Model:** 
<code>( recordid, otherrecordid*, representation*, filedesc, maintenancestatus, publicationstatus?, maintenanceagency, languagedeclaration*, conventiondeclaration*, localtypedeclaration*, localcontrol*, maintenancehistory, sources? )</code>

**May contain**

  * [recordid](#recordid)
  * [otherrecordid](#otherrecordid)
  * [representation](#representation)
  * [filedesc](#filedesc)
  * [maintenancestatus](#maintenancestatus)
  * [publicationstatus](#publicationstatus)
  * [maintenanceagency](#maintenanceagency)
  * [languagedeclaration](#languagedeclaration)
  * [conventiondeclaration](#conventiondeclaration)
  * [localtypedeclaration](#localtypedeclaration)
  * [localcontrol](#localcontrol)
  * [maintenancehistory](#maintenancehistory)
  * [sources](#sources)

**May be contained in**

  * [ead](#ead)

###controlaccess<a name="controlaccess"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | persname | corpname | famname | geogname | name | occupation | subject | genreform | function | title | controlaccess )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [persname](#persname)
  * [corpname](#corpname)
  * [famname](#famname)
  * [geogname](#geogname)
  * [name](#name)
  * [occupation](#occupation)
  * [subject](#subject)
  * [genreform](#genreform)
  * [function](#function)
  * [title](#title)
  * [controlaccess](#controlaccess)

**May be contained in**

  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)
  * [controlaccess](#controlaccess)

###controlnote<a name="controlnote"/>
**Content Model:** 
<code>( chronlist | list | table | blockquote | p )+</code>

**May contain**

  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)

**May be contained in**

  * [notestmt](#notestmt)

###conventiondeclaration<a name="conventiondeclaration"/>
**Content Model:** 
<code>( abbr?, citation, descriptivenote? )</code>

**May contain**

  * [abbr](#abbr)
  * [citation](#citation)
  * [descriptivenote](#descriptivenote)

**May be contained in**

  * [control](#control)

###corpname<a name="corpname"/>
**Content Model:** 
<code>( part )+</code>

**May contain**

  * [part](#part)

**May be contained in**

  * [abstract](#abstract)
  * [archref](#archref)
  * [bibref](#bibref)
  * [controlaccess](#controlaccess)
  * [entry](#entry)
  * [event](#event)
  * [indexentry](#indexentry)
  * [item](#item)
  * [namegrp](#namegrp)
  * [origination](#origination)
  * [p](#p)
  * [physfacet](#physfacet)
  * [ref](#ref)
  * [repository](#repository)
  * [unittitle](#unittitle)

###custodhist<a name="custodhist"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | custodhist )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [custodhist](#custodhist)

**May be contained in**

  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)
  * [custodhist](#custodhist)

###dao<a name="dao"/>
**Content Model:** 
<code>( descriptivenote )?</code>

**May contain**

  * [descriptivenote](#descriptivenote)

**May be contained in**

  * [daoset](#daoset)
  * [did](#did)

###daoset<a name="daoset"/>
**Content Model:** 
<code>( dao, dao+, descriptivenote? )</code>

**May contain**

  * [dao](#dao)
  * [dao](#dao)
  * [descriptivenote](#descriptivenote)

**May be contained in**

  * [did](#did)

###date<a name="date"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [abstract](#abstract)
  * [archref](#archref)
  * [bibref](#bibref)
  * [entry](#entry)
  * [event](#event)
  * [item](#item)
  * [p](#p)
  * [physfacet](#physfacet)
  * [publicationstmt](#publicationstmt)
  * [ref](#ref)
  * [unittitle](#unittitle)

###daterange<a name="daterange"/>
**Content Model:** 
<code>( fromdate?, todate? )</code>

**May contain**

  * [fromdate](#fromdate)
  * [todate](#todate)

**May be contained in**

  * [chronitem](#chronitem)
  * [dateset](#dateset)
  * [localcontrol](#localcontrol)
  * [relation](#relation)
  * [unitdatestructured](#unitdatestructured)

###dateset<a name="dateset"/>
**Content Model:** 
<code>( ( datesingle | daterange ), ( datesingle | daterange )+ )</code>

**May contain**

  * [datesingle](#datesingle)
  * [daterange](#daterange)
  * [datesingle](#datesingle)
  * [daterange](#daterange)

**May be contained in**

  * [chronitem](#chronitem)
  * [relation](#relation)
  * [unitdatestructured](#unitdatestructured)

###datesingle<a name="datesingle"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [chronitem](#chronitem)
  * [dateset](#dateset)
  * [localcontrol](#localcontrol)
  * [relation](#relation)
  * [unitdatestructured](#unitdatestructured)

###defitem<a name="defitem"/>
**Content Model:** 
<code>( label, item )</code>

**May contain**

  * [label](#label)
  * [item](#item)

**May be contained in**

  * [list](#list)

###descriptivenote<a name="descriptivenote"/>
**Content Model:** 
<code>( p )+</code>

**May contain**

  * [p](#p)

**May be contained in**

  * [conventiondeclaration](#conventiondeclaration)
  * [dao](#dao)
  * [daoset](#daoset)
  * [langmaterial](#langmaterial)
  * [languagedeclaration](#languagedeclaration)
  * [languageset](#languageset)
  * [localtypedeclaration](#localtypedeclaration)
  * [maintenanceagency](#maintenanceagency)
  * [physdescstructured](#physdescstructured)
  * [relation](#relation)
  * [source](#source)

###did<a name="did"/>
**Content Model:** 
<code>( head?, ( abstract | container | dao | daoset | didnote | langmaterial | materialspec | origination | physdescset | physdesc | physdescstructured | physloc | repository | unitdate | unitdatestructured | unitid | unittitle )+ )</code>

**May contain**

  * [head](#head)
  * [abstract](#abstract)
  * [container](#container)
  * [dao](#dao)
  * [daoset](#daoset)
  * [didnote](#didnote)
  * [langmaterial](#langmaterial)
  * [materialspec](#materialspec)
  * [origination](#origination)
  * [physdescset](#physdescset)
  * [physdesc](#physdesc)
  * [physdescstructured](#physdescstructured)
  * [physloc](#physloc)
  * [repository](#repository)
  * [unitdate](#unitdate)
  * [unitdatestructured](#unitdatestructured)
  * [unitid](#unitid)
  * [unittitle](#unittitle)

**May be contained in**

  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)

###didnote<a name="didnote"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [did](#did)

###dimensions<a name="dimensions"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref | dimensions )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)
  * [dimensions](#dimensions)

**May be contained in**

  * [dimensions](#dimensions)
  * [physdescstructured](#physdescstructured)

###dsc<a name="dsc"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p )*, thead?, ( c+ | c01+ )? )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [thead](#thead)
  * [c](#c)
  * [c01](#c01)

**May be contained in**

  * [archdesc](#archdesc)

###ead<a name="ead"/>
**Content Model:** 
<code>( control, archdesc )</code>

**May contain**

  * [control](#control)
  * [archdesc](#archdesc)

**May be contained in**


###edition<a name="edition"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [editionstmt](#editionstmt)

###editionstmt<a name="editionstmt"/>
**Content Model:** 
<code>( edition | p )+</code>

**May contain**

  * [edition](#edition)
  * [p](#p)

**May be contained in**

  * [filedesc](#filedesc)

###emph<a name="emph"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [abstract](#abstract)
  * [addressline](#addressline)
  * [archref](#archref)
  * [author](#author)
  * [bibref](#bibref)
  * [citation](#citation)
  * [container](#container)
  * [date](#date)
  * [datesingle](#datesingle)
  * [didnote](#didnote)
  * [dimensions](#dimensions)
  * [edition](#edition)
  * [emph](#emph)
  * [entry](#entry)
  * [event](#event)
  * [fromdate](#fromdate)
  * [head](#head)
  * [head01](#head01)
  * [head02](#head02)
  * [head03](#head03)
  * [item](#item)
  * [label](#label)
  * [materialspec](#materialspec)
  * [num](#num)
  * [p](#p)
  * [part](#part)
  * [physdesc](#physdesc)
  * [physfacet](#physfacet)
  * [physloc](#physloc)
  * [publisher](#publisher)
  * [quote](#quote)
  * [ref](#ref)
  * [sponsor](#sponsor)
  * [subtitle](#subtitle)
  * [titleproper](#titleproper)
  * [todate](#todate)
  * [unitdate](#unitdate)
  * [unitid](#unitid)
  * [unittitle](#unittitle)

###entry<a name="entry"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref | date | footnote | num | quote | persname | corpname | famname | geogname | name | occupation | subject | genreform | function | title | list )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)
  * [date](#date)
  * [footnote](#footnote)
  * [num](#num)
  * [quote](#quote)
  * [persname](#persname)
  * [corpname](#corpname)
  * [famname](#famname)
  * [geogname](#geogname)
  * [name](#name)
  * [occupation](#occupation)
  * [subject](#subject)
  * [genreform](#genreform)
  * [function](#function)
  * [title](#title)
  * [list](#list)

**May be contained in**

  * [row](#row)

###event<a name="event"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref | date | footnote | num | quote | persname | corpname | famname | geogname | name | occupation | subject | genreform | function | title | list )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)
  * [date](#date)
  * [footnote](#footnote)
  * [num](#num)
  * [quote](#quote)
  * [persname](#persname)
  * [corpname](#corpname)
  * [famname](#famname)
  * [geogname](#geogname)
  * [name](#name)
  * [occupation](#occupation)
  * [subject](#subject)
  * [genreform](#genreform)
  * [function](#function)
  * [title](#title)
  * [list](#list)

**May be contained in**

  * [chronitem](#chronitem)
  * [chronitemset](#chronitemset)

###eventdatetime<a name="eventdatetime"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [maintenanceevent](#maintenanceevent)

###eventdescription<a name="eventdescription"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [maintenanceevent](#maintenanceevent)

###eventtype<a name="eventtype"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [maintenanceevent](#maintenanceevent)

###expan<a name="expan"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [abstract](#abstract)
  * [addressline](#addressline)
  * [archref](#archref)
  * [author](#author)
  * [bibref](#bibref)
  * [citation](#citation)
  * [container](#container)
  * [date](#date)
  * [datesingle](#datesingle)
  * [didnote](#didnote)
  * [dimensions](#dimensions)
  * [edition](#edition)
  * [emph](#emph)
  * [entry](#entry)
  * [event](#event)
  * [fromdate](#fromdate)
  * [head](#head)
  * [head01](#head01)
  * [head02](#head02)
  * [head03](#head03)
  * [item](#item)
  * [label](#label)
  * [materialspec](#materialspec)
  * [num](#num)
  * [p](#p)
  * [part](#part)
  * [physdesc](#physdesc)
  * [physfacet](#physfacet)
  * [physloc](#physloc)
  * [publisher](#publisher)
  * [quote](#quote)
  * [ref](#ref)
  * [sponsor](#sponsor)
  * [subtitle](#subtitle)
  * [titleproper](#titleproper)
  * [todate](#todate)
  * [unitdate](#unitdate)
  * [unitid](#unitid)
  * [unittitle](#unittitle)

###famname<a name="famname"/>
**Content Model:** 
<code>( part )+</code>

**May contain**

  * [part](#part)

**May be contained in**

  * [abstract](#abstract)
  * [archref](#archref)
  * [bibref](#bibref)
  * [controlaccess](#controlaccess)
  * [entry](#entry)
  * [event](#event)
  * [indexentry](#indexentry)
  * [item](#item)
  * [namegrp](#namegrp)
  * [origination](#origination)
  * [p](#p)
  * [physfacet](#physfacet)
  * [ref](#ref)
  * [repository](#repository)
  * [unittitle](#unittitle)

###filedesc<a name="filedesc"/>
**Content Model:** 
<code>( titlestmt, editionstmt?, publicationstmt?, seriesstmt?, notestmt? )</code>

**May contain**

  * [titlestmt](#titlestmt)
  * [editionstmt](#editionstmt)
  * [publicationstmt](#publicationstmt)
  * [seriesstmt](#seriesstmt)
  * [notestmt](#notestmt)

**May be contained in**

  * [control](#control)

###fileplan<a name="fileplan"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | fileplan )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [fileplan](#fileplan)

**May be contained in**

  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)
  * [fileplan](#fileplan)

###footnote<a name="footnote"/>
**Content Model:** 
<code>( chronlist | list | table | blockquote | p )+</code>

**May contain**

  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)

**May be contained in**

  * [abstract](#abstract)
  * [archref](#archref)
  * [bibref](#bibref)
  * [entry](#entry)
  * [event](#event)
  * [item](#item)
  * [p](#p)
  * [physfacet](#physfacet)
  * [ref](#ref)
  * [unittitle](#unittitle)

###foreign<a name="foreign"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [abstract](#abstract)
  * [addressline](#addressline)
  * [archref](#archref)
  * [author](#author)
  * [bibref](#bibref)
  * [citation](#citation)
  * [container](#container)
  * [date](#date)
  * [datesingle](#datesingle)
  * [didnote](#didnote)
  * [dimensions](#dimensions)
  * [edition](#edition)
  * [emph](#emph)
  * [entry](#entry)
  * [event](#event)
  * [fromdate](#fromdate)
  * [head](#head)
  * [head01](#head01)
  * [head02](#head02)
  * [head03](#head03)
  * [item](#item)
  * [label](#label)
  * [materialspec](#materialspec)
  * [num](#num)
  * [p](#p)
  * [part](#part)
  * [physdesc](#physdesc)
  * [physfacet](#physfacet)
  * [physloc](#physloc)
  * [publisher](#publisher)
  * [quote](#quote)
  * [sponsor](#sponsor)
  * [subtitle](#subtitle)
  * [titleproper](#titleproper)
  * [todate](#todate)
  * [unitdate](#unitdate)
  * [unitid](#unitid)
  * [unittitle](#unittitle)

###fromdate<a name="fromdate"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [daterange](#daterange)

###function<a name="function"/>
**Content Model:** 
<code>( part )+</code>

**May contain**

  * [part](#part)

**May be contained in**

  * [abstract](#abstract)
  * [archref](#archref)
  * [bibref](#bibref)
  * [controlaccess](#controlaccess)
  * [entry](#entry)
  * [event](#event)
  * [indexentry](#indexentry)
  * [item](#item)
  * [namegrp](#namegrp)
  * [p](#p)
  * [physfacet](#physfacet)
  * [ref](#ref)
  * [unittitle](#unittitle)

###genreform<a name="genreform"/>
**Content Model:** 
<code>( part )+</code>

**May contain**

  * [part](#part)

**May be contained in**

  * [abstract](#abstract)
  * [archref](#archref)
  * [bibref](#bibref)
  * [controlaccess](#controlaccess)
  * [entry](#entry)
  * [event](#event)
  * [indexentry](#indexentry)
  * [item](#item)
  * [namegrp](#namegrp)
  * [p](#p)
  * [physfacet](#physfacet)
  * [ref](#ref)
  * [unittitle](#unittitle)

###geogname<a name="geogname"/>
**Content Model:** 
<code>( part+, geographiccoordinates* )</code>

**May contain**

  * [part](#part)
  * [geographiccoordinates](#geographiccoordinates)

**May be contained in**

  * [abstract](#abstract)
  * [archref](#archref)
  * [bibref](#bibref)
  * [chronitem](#chronitem)
  * [chronitemset](#chronitemset)
  * [controlaccess](#controlaccess)
  * [entry](#entry)
  * [event](#event)
  * [indexentry](#indexentry)
  * [item](#item)
  * [namegrp](#namegrp)
  * [p](#p)
  * [physfacet](#physfacet)
  * [ref](#ref)
  * [relation](#relation)
  * [unittitle](#unittitle)

###geographiccoordinates<a name="geographiccoordinates"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [geogname](#geogname)

###head<a name="head"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [accessrestrict](#accessrestrict)
  * [accruals](#accruals)
  * [acqinfo](#acqinfo)
  * [altformavail](#altformavail)
  * [appraisal](#appraisal)
  * [arrangement](#arrangement)
  * [bibliography](#bibliography)
  * [bioghist](#bioghist)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)
  * [chronlist](#chronlist)
  * [controlaccess](#controlaccess)
  * [custodhist](#custodhist)
  * [did](#did)
  * [dsc](#dsc)
  * [fileplan](#fileplan)
  * [index](#index)
  * [legalstatus](#legalstatus)
  * [list](#list)
  * [odd](#odd)
  * [originalsloc](#originalsloc)
  * [otherfindaid](#otherfindaid)
  * [phystech](#phystech)
  * [prefercite](#prefercite)
  * [processinfo](#processinfo)
  * [relatedmaterial](#relatedmaterial)
  * [scopecontent](#scopecontent)
  * [separatedmaterial](#separatedmaterial)
  * [table](#table)
  * [userestrict](#userestrict)

###head01<a name="head01"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [listhead](#listhead)

###head02<a name="head02"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [listhead](#listhead)

###head03<a name="head03"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [listhead](#listhead)

###index<a name="index"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p )*, ( ( listhead?, indexentry+ ) | index+ ) )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [listhead](#listhead)
  * [indexentry](#indexentry)
  * [index](#index)

**May be contained in**

  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)
  * [index](#index)

###indexentry<a name="indexentry"/>
**Content Model:** 
<code>( ( namegrp | persname | corpname | famname | geogname | name | occupation | subject | genreform | function | title ), ( ptrgrp | ptr | ref )?, indexentry* )</code>

**May contain**

  * [namegrp](#namegrp)
  * [persname](#persname)
  * [corpname](#corpname)
  * [famname](#famname)
  * [geogname](#geogname)
  * [name](#name)
  * [occupation](#occupation)
  * [subject](#subject)
  * [genreform](#genreform)
  * [function](#function)
  * [title](#title)
  * [ptrgrp](#ptrgrp)
  * [ptr](#ptr)
  * [ref](#ref)
  * [indexentry](#indexentry)

**May be contained in**

  * [index](#index)
  * [indexentry](#indexentry)

###item<a name="item"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref | date | footnote | num | quote | persname | corpname | famname | geogname | name | occupation | subject | genreform | function | title | list )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)
  * [date](#date)
  * [footnote](#footnote)
  * [num](#num)
  * [quote](#quote)
  * [persname](#persname)
  * [corpname](#corpname)
  * [famname](#famname)
  * [geogname](#geogname)
  * [name](#name)
  * [occupation](#occupation)
  * [subject](#subject)
  * [genreform](#genreform)
  * [function](#function)
  * [title](#title)
  * [list](#list)

**May be contained in**

  * [defitem](#defitem)
  * [list](#list)

###label<a name="label"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [defitem](#defitem)

###langmaterial<a name="langmaterial"/>
**Content Model:** 
<code>( ( language | languageset )+, descriptivenote? )</code>

**May contain**

  * [language](#language)
  * [languageset](#languageset)
  * [descriptivenote](#descriptivenote)

**May be contained in**

  * [did](#did)

###language<a name="language"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [langmaterial](#langmaterial)
  * [languagedeclaration](#languagedeclaration)
  * [languageset](#languageset)

###languagedeclaration<a name="languagedeclaration"/>
**Content Model:** 
<code>( language, script, descriptivenote? )</code>

**May contain**

  * [language](#language)
  * [script](#script)
  * [descriptivenote](#descriptivenote)

**May be contained in**

  * [control](#control)

###languageset<a name="languageset"/>
**Content Model:** 
<code>( language+, script+, descriptivenote? )</code>

**May contain**

  * [language](#language)
  * [script](#script)
  * [descriptivenote](#descriptivenote)

**May be contained in**

  * [langmaterial](#langmaterial)

###lb<a name="lb"/>
**Content Model:** 
<code>EMPTY</code>

**May contain**


**May be contained in**

  * [abstract](#abstract)
  * [addressline](#addressline)
  * [archref](#archref)
  * [author](#author)
  * [bibref](#bibref)
  * [citation](#citation)
  * [container](#container)
  * [date](#date)
  * [datesingle](#datesingle)
  * [didnote](#didnote)
  * [dimensions](#dimensions)
  * [edition](#edition)
  * [emph](#emph)
  * [entry](#entry)
  * [event](#event)
  * [fromdate](#fromdate)
  * [head](#head)
  * [head01](#head01)
  * [head02](#head02)
  * [head03](#head03)
  * [item](#item)
  * [label](#label)
  * [materialspec](#materialspec)
  * [num](#num)
  * [p](#p)
  * [part](#part)
  * [physdesc](#physdesc)
  * [physfacet](#physfacet)
  * [physloc](#physloc)
  * [publisher](#publisher)
  * [quote](#quote)
  * [ref](#ref)
  * [sponsor](#sponsor)
  * [subtitle](#subtitle)
  * [titleproper](#titleproper)
  * [todate](#todate)
  * [unitdate](#unitdate)
  * [unitid](#unitid)
  * [unittitle](#unittitle)

###legalstatus<a name="legalstatus"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | legalstatus )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [legalstatus](#legalstatus)

**May be contained in**

  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)
  * [legalstatus](#legalstatus)

###list<a name="list"/>
**Content Model:** 
<code>( head?, ( item+ | ( listhead?, defitem+ ) ) )</code>

**May contain**

  * [head](#head)
  * [item](#item)
  * [listhead](#listhead)
  * [defitem](#defitem)

**May be contained in**

  * [accessrestrict](#accessrestrict)
  * [accruals](#accruals)
  * [acqinfo](#acqinfo)
  * [altformavail](#altformavail)
  * [appraisal](#appraisal)
  * [arrangement](#arrangement)
  * [bibliography](#bibliography)
  * [bioghist](#bioghist)
  * [blockquote](#blockquote)
  * [controlaccess](#controlaccess)
  * [controlnote](#controlnote)
  * [custodhist](#custodhist)
  * [dsc](#dsc)
  * [entry](#entry)
  * [event](#event)
  * [fileplan](#fileplan)
  * [footnote](#footnote)
  * [index](#index)
  * [item](#item)
  * [legalstatus](#legalstatus)
  * [odd](#odd)
  * [originalsloc](#originalsloc)
  * [otherfindaid](#otherfindaid)
  * [p](#p)
  * [phystech](#phystech)
  * [prefercite](#prefercite)
  * [processinfo](#processinfo)
  * [relatedmaterial](#relatedmaterial)
  * [scopecontent](#scopecontent)
  * [separatedmaterial](#separatedmaterial)
  * [userestrict](#userestrict)

###listhead<a name="listhead"/>
**Content Model:** 
<code>( head01?, head02?, head03? )</code>

**May contain**

  * [head01](#head01)
  * [head02](#head02)
  * [head03](#head03)

**May be contained in**

  * [chronlist](#chronlist)
  * [index](#index)
  * [list](#list)

###localcontrol<a name="localcontrol"/>
**Content Model:** 
<code>( term?, ( datesingle | daterange )? )</code>

**May contain**

  * [term](#term)
  * [datesingle](#datesingle)
  * [daterange](#daterange)

**May be contained in**

  * [control](#control)

###localtypedeclaration<a name="localtypedeclaration"/>
**Content Model:** 
<code>( abbr?, citation, descriptivenote? )</code>

**May contain**

  * [abbr](#abbr)
  * [citation](#citation)
  * [descriptivenote](#descriptivenote)

**May be contained in**

  * [control](#control)

###maintenanceagency<a name="maintenanceagency"/>
**Content Model:** 
<code>( agencycode?, otheragencycode*, agencyname+, descriptivenote? )</code>

**May contain**

  * [agencycode](#agencycode)
  * [otheragencycode](#otheragencycode)
  * [agencyname](#agencyname)
  * [descriptivenote](#descriptivenote)

**May be contained in**

  * [control](#control)

###maintenanceevent<a name="maintenanceevent"/>
**Content Model:** 
<code>( eventtype, eventdatetime, agenttype, agent, eventdescription* )</code>

**May contain**

  * [eventtype](#eventtype)
  * [eventdatetime](#eventdatetime)
  * [agenttype](#agenttype)
  * [agent](#agent)
  * [eventdescription](#eventdescription)

**May be contained in**

  * [maintenancehistory](#maintenancehistory)

###maintenancehistory<a name="maintenancehistory"/>
**Content Model:** 
<code>( maintenanceevent )+</code>

**May contain**

  * [maintenanceevent](#maintenanceevent)

**May be contained in**

  * [control](#control)

###maintenancestatus<a name="maintenancestatus"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [control](#control)

###materialspec<a name="materialspec"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [did](#did)

###name<a name="name"/>
**Content Model:** 
<code>( part )+</code>

**May contain**

  * [part](#part)

**May be contained in**

  * [abstract](#abstract)
  * [archref](#archref)
  * [bibref](#bibref)
  * [controlaccess](#controlaccess)
  * [entry](#entry)
  * [event](#event)
  * [indexentry](#indexentry)
  * [item](#item)
  * [namegrp](#namegrp)
  * [origination](#origination)
  * [p](#p)
  * [physfacet](#physfacet)
  * [ref](#ref)
  * [repository](#repository)
  * [unittitle](#unittitle)

###namegrp<a name="namegrp"/>
**Content Model:** 
<code>( persname | corpname | famname | geogname | name | occupation | subject | genreform | function | title )+</code>

**May contain**

  * [persname](#persname)
  * [corpname](#corpname)
  * [famname](#famname)
  * [geogname](#geogname)
  * [name](#name)
  * [occupation](#occupation)
  * [subject](#subject)
  * [genreform](#genreform)
  * [function](#function)
  * [title](#title)

**May be contained in**

  * [indexentry](#indexentry)

###notestmt<a name="notestmt"/>
**Content Model:** 
<code>( controlnote )+</code>

**May contain**

  * [controlnote](#controlnote)

**May be contained in**

  * [filedesc](#filedesc)

###num<a name="num"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [abstract](#abstract)
  * [archref](#archref)
  * [bibref](#bibref)
  * [entry](#entry)
  * [event](#event)
  * [item](#item)
  * [p](#p)
  * [physfacet](#physfacet)
  * [publicationstmt](#publicationstmt)
  * [ref](#ref)
  * [seriesstmt](#seriesstmt)
  * [unittitle](#unittitle)

###occupation<a name="occupation"/>
**Content Model:** 
<code>( part )+</code>

**May contain**

  * [part](#part)

**May be contained in**

  * [abstract](#abstract)
  * [archref](#archref)
  * [bibref](#bibref)
  * [controlaccess](#controlaccess)
  * [entry](#entry)
  * [event](#event)
  * [indexentry](#indexentry)
  * [item](#item)
  * [namegrp](#namegrp)
  * [p](#p)
  * [physfacet](#physfacet)
  * [ref](#ref)
  * [unittitle](#unittitle)

###odd<a name="odd"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | odd )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [odd](#odd)

**May be contained in**

  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)
  * [odd](#odd)

###originalsloc<a name="originalsloc"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | originalsloc )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [originalsloc](#originalsloc)

**May be contained in**

  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)
  * [originalsloc](#originalsloc)

###origination<a name="origination"/>
**Content Model:** 
<code>( corpname | famname | name | persname )+</code>

**May contain**

  * [corpname](#corpname)
  * [famname](#famname)
  * [name](#name)
  * [persname](#persname)

**May be contained in**

  * [did](#did)

###otheragencycode<a name="otheragencycode"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [maintenanceagency](#maintenanceagency)

###otherfindaid<a name="otherfindaid"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | otherfindaid | archref | bibref )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [otherfindaid](#otherfindaid)
  * [archref](#archref)
  * [bibref](#bibref)

**May be contained in**

  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)
  * [otherfindaid](#otherfindaid)

###otherrecordid<a name="otherrecordid"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [control](#control)

###p<a name="p"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref | date | footnote | num | quote | persname | corpname | famname | geogname | name | occupation | subject | genreform | function | title | list )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)
  * [date](#date)
  * [footnote](#footnote)
  * [num](#num)
  * [quote](#quote)
  * [persname](#persname)
  * [corpname](#corpname)
  * [famname](#famname)
  * [geogname](#geogname)
  * [name](#name)
  * [occupation](#occupation)
  * [subject](#subject)
  * [genreform](#genreform)
  * [function](#function)
  * [title](#title)
  * [list](#list)

**May be contained in**

  * [accessrestrict](#accessrestrict)
  * [accruals](#accruals)
  * [acqinfo](#acqinfo)
  * [altformavail](#altformavail)
  * [appraisal](#appraisal)
  * [arrangement](#arrangement)
  * [bibliography](#bibliography)
  * [bioghist](#bioghist)
  * [blockquote](#blockquote)
  * [controlaccess](#controlaccess)
  * [controlnote](#controlnote)
  * [custodhist](#custodhist)
  * [descriptivenote](#descriptivenote)
  * [dsc](#dsc)
  * [editionstmt](#editionstmt)
  * [fileplan](#fileplan)
  * [footnote](#footnote)
  * [index](#index)
  * [legalstatus](#legalstatus)
  * [odd](#odd)
  * [originalsloc](#originalsloc)
  * [otherfindaid](#otherfindaid)
  * [phystech](#phystech)
  * [prefercite](#prefercite)
  * [processinfo](#processinfo)
  * [publicationstmt](#publicationstmt)
  * [relatedmaterial](#relatedmaterial)
  * [scopecontent](#scopecontent)
  * [separatedmaterial](#separatedmaterial)
  * [seriesstmt](#seriesstmt)
  * [userestrict](#userestrict)

###part<a name="part"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [corpname](#corpname)
  * [famname](#famname)
  * [function](#function)
  * [genreform](#genreform)
  * [geogname](#geogname)
  * [name](#name)
  * [occupation](#occupation)
  * [persname](#persname)
  * [subject](#subject)
  * [title](#title)

###persname<a name="persname"/>
**Content Model:** 
<code>( part )+</code>

**May contain**

  * [part](#part)

**May be contained in**

  * [abstract](#abstract)
  * [archref](#archref)
  * [bibref](#bibref)
  * [controlaccess](#controlaccess)
  * [entry](#entry)
  * [event](#event)
  * [indexentry](#indexentry)
  * [item](#item)
  * [namegrp](#namegrp)
  * [origination](#origination)
  * [p](#p)
  * [physfacet](#physfacet)
  * [ref](#ref)
  * [repository](#repository)
  * [unittitle](#unittitle)

###physdesc<a name="physdesc"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [did](#did)

###physdescset<a name="physdescset"/>
**Content Model:** 
<code>( physdescstructured, physdescstructured+ )</code>

**May contain**

  * [physdescstructured](#physdescstructured)
  * [physdescstructured](#physdescstructured)

**May be contained in**

  * [did](#did)

###physdescstructured<a name="physdescstructured"/>
**Content Model:** 
<code>( quantity, unittype, ( physfacet | dimensions )*, descriptivenote? )</code>

**May contain**

  * [quantity](#quantity)
  * [unittype](#unittype)
  * [physfacet](#physfacet)
  * [dimensions](#dimensions)
  * [descriptivenote](#descriptivenote)

**May be contained in**

  * [did](#did)
  * [physdescset](#physdescset)

###physfacet<a name="physfacet"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref | persname | corpname | famname | geogname | name | occupation | subject | genreform | function | title | date | footnote | num | quote )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)
  * [persname](#persname)
  * [corpname](#corpname)
  * [famname](#famname)
  * [geogname](#geogname)
  * [name](#name)
  * [occupation](#occupation)
  * [subject](#subject)
  * [genreform](#genreform)
  * [function](#function)
  * [title](#title)
  * [date](#date)
  * [footnote](#footnote)
  * [num](#num)
  * [quote](#quote)

**May be contained in**

  * [physdescstructured](#physdescstructured)

###physloc<a name="physloc"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [did](#did)

###phystech<a name="phystech"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | phystech )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [phystech](#phystech)

**May be contained in**

  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)
  * [phystech](#phystech)

###prefercite<a name="prefercite"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | prefercite )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [prefercite](#prefercite)

**May be contained in**

  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)
  * [prefercite](#prefercite)

###processinfo<a name="processinfo"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | processinfo )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [processinfo](#processinfo)

**May be contained in**

  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)
  * [processinfo](#processinfo)

###ptr<a name="ptr"/>
**Content Model:** 
<code>EMPTY</code>

**May contain**


**May be contained in**

  * [abstract](#abstract)
  * [addressline](#addressline)
  * [archref](#archref)
  * [author](#author)
  * [bibref](#bibref)
  * [citation](#citation)
  * [container](#container)
  * [date](#date)
  * [datesingle](#datesingle)
  * [didnote](#didnote)
  * [dimensions](#dimensions)
  * [edition](#edition)
  * [emph](#emph)
  * [entry](#entry)
  * [event](#event)
  * [fromdate](#fromdate)
  * [head](#head)
  * [head01](#head01)
  * [head02](#head02)
  * [head03](#head03)
  * [indexentry](#indexentry)
  * [item](#item)
  * [label](#label)
  * [materialspec](#materialspec)
  * [num](#num)
  * [p](#p)
  * [part](#part)
  * [physdesc](#physdesc)
  * [physfacet](#physfacet)
  * [physloc](#physloc)
  * [ptrgrp](#ptrgrp)
  * [publisher](#publisher)
  * [quote](#quote)
  * [ref](#ref)
  * [sponsor](#sponsor)
  * [subtitle](#subtitle)
  * [titleproper](#titleproper)
  * [todate](#todate)
  * [unitdate](#unitdate)
  * [unitid](#unitid)
  * [unittitle](#unittitle)

###ptrgrp<a name="ptrgrp"/>
**Content Model:** 
<code>( ptr | ref )+</code>

**May contain**

  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [indexentry](#indexentry)

###publicationstatus<a name="publicationstatus"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [control](#control)

###publicationstmt<a name="publicationstmt"/>
**Content Model:** 
<code>( publisher | date | address | num | p )+</code>

**May contain**

  * [publisher](#publisher)
  * [date](#date)
  * [address](#address)
  * [num](#num)
  * [p](#p)

**May be contained in**

  * [filedesc](#filedesc)

###publisher<a name="publisher"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [publicationstmt](#publicationstmt)

###quantity<a name="quantity"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [physdescstructured](#physdescstructured)

###quote<a name="quote"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [abstract](#abstract)
  * [archref](#archref)
  * [bibref](#bibref)
  * [entry](#entry)
  * [event](#event)
  * [item](#item)
  * [p](#p)
  * [physfacet](#physfacet)
  * [ref](#ref)
  * [unittitle](#unittitle)

###recordid<a name="recordid"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [control](#control)

###ref<a name="ref"/>
**Content Model:** 
<code>( TEXT | abbr | expan | emph | lb | ptr | quote | num | footnote | date | persname | corpname | famname | geogname | name | occupation | subject | genreform | function | title )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [expan](#expan)
  * [emph](#emph)
  * [lb](#lb)
  * [ptr](#ptr)
  * [quote](#quote)
  * [num](#num)
  * [footnote](#footnote)
  * [date](#date)
  * [persname](#persname)
  * [corpname](#corpname)
  * [famname](#famname)
  * [geogname](#geogname)
  * [name](#name)
  * [occupation](#occupation)
  * [subject](#subject)
  * [genreform](#genreform)
  * [function](#function)
  * [title](#title)

**May be contained in**

  * [abstract](#abstract)
  * [addressline](#addressline)
  * [archref](#archref)
  * [author](#author)
  * [bibref](#bibref)
  * [citation](#citation)
  * [container](#container)
  * [date](#date)
  * [datesingle](#datesingle)
  * [didnote](#didnote)
  * [dimensions](#dimensions)
  * [edition](#edition)
  * [emph](#emph)
  * [entry](#entry)
  * [event](#event)
  * [fromdate](#fromdate)
  * [head](#head)
  * [head01](#head01)
  * [head02](#head02)
  * [head03](#head03)
  * [indexentry](#indexentry)
  * [item](#item)
  * [label](#label)
  * [materialspec](#materialspec)
  * [num](#num)
  * [p](#p)
  * [part](#part)
  * [physdesc](#physdesc)
  * [physfacet](#physfacet)
  * [physloc](#physloc)
  * [ptrgrp](#ptrgrp)
  * [publisher](#publisher)
  * [quote](#quote)
  * [sponsor](#sponsor)
  * [subtitle](#subtitle)
  * [titleproper](#titleproper)
  * [todate](#todate)
  * [unitdate](#unitdate)
  * [unitid](#unitid)
  * [unittitle](#unittitle)

###relatedmaterial<a name="relatedmaterial"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | relatedmaterial | archref | bibref )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [relatedmaterial](#relatedmaterial)
  * [archref](#archref)
  * [bibref](#bibref)

**May be contained in**

  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)
  * [relatedmaterial](#relatedmaterial)

###relation<a name="relation"/>
**Content Model:** 
<code>( relationentry*, ( datesingle | daterange | dateset )?, geogname?, descriptivenote? )</code>

**May contain**

  * [relationentry](#relationentry)
  * [datesingle](#datesingle)
  * [daterange](#daterange)
  * [dateset](#dateset)
  * [geogname](#geogname)
  * [descriptivenote](#descriptivenote)

**May be contained in**

  * [relations](#relations)

###relationentry<a name="relationentry"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [relation](#relation)

###relations<a name="relations"/>
**Content Model:** 
<code>( relation )+</code>

**May contain**

  * [relation](#relation)

**May be contained in**

  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)

###repository<a name="repository"/>
**Content Model:** 
<code>( ( corpname | famname | name | persname )+, address? )</code>

**May contain**

  * [corpname](#corpname)
  * [famname](#famname)
  * [name](#name)
  * [persname](#persname)
  * [address](#address)

**May be contained in**

  * [did](#did)

###representation<a name="representation"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [control](#control)

###row<a name="row"/>
**Content Model:** 
<code>( entry )+</code>

**May contain**

  * [entry](#entry)

**May be contained in**

  * [tbody](#tbody)
  * [thead](#thead)

###scopecontent<a name="scopecontent"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | scopecontent )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [scopecontent](#scopecontent)

**May be contained in**

  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)
  * [scopecontent](#scopecontent)

###script<a name="script"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [languagedeclaration](#languagedeclaration)
  * [languageset](#languageset)

###separatedmaterial<a name="separatedmaterial"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | separatedmaterial | archref | bibref )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [separatedmaterial](#separatedmaterial)
  * [archref](#archref)
  * [bibref](#bibref)

**May be contained in**

  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)
  * [separatedmaterial](#separatedmaterial)

###seriesstmt<a name="seriesstmt"/>
**Content Model:** 
<code>( titleproper | num | p )+</code>

**May contain**

  * [titleproper](#titleproper)
  * [num](#num)
  * [p](#p)

**May be contained in**

  * [filedesc](#filedesc)

###source<a name="source"/>
**Content Model:** 
<code>( sourceentry*, descriptivenote? )</code>

**May contain**

  * [sourceentry](#sourceentry)
  * [descriptivenote](#descriptivenote)

**May be contained in**

  * [sources](#sources)

###sourceentry<a name="sourceentry"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [source](#source)

###sources<a name="sources"/>
**Content Model:** 
<code>( source )+</code>

**May contain**

  * [source](#source)

**May be contained in**

  * [control](#control)

###sponsor<a name="sponsor"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [titlestmt](#titlestmt)

###subject<a name="subject"/>
**Content Model:** 
<code>( part )+</code>

**May contain**

  * [part](#part)

**May be contained in**

  * [abstract](#abstract)
  * [archref](#archref)
  * [bibref](#bibref)
  * [controlaccess](#controlaccess)
  * [entry](#entry)
  * [event](#event)
  * [indexentry](#indexentry)
  * [item](#item)
  * [namegrp](#namegrp)
  * [p](#p)
  * [physfacet](#physfacet)
  * [ref](#ref)
  * [unittitle](#unittitle)

###subtitle<a name="subtitle"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [titlestmt](#titlestmt)

###table<a name="table"/>
**Content Model:** 
<code>( head?, tgroup+ )</code>

**May contain**

  * [head](#head)
  * [tgroup](#tgroup)

**May be contained in**

  * [accessrestrict](#accessrestrict)
  * [accruals](#accruals)
  * [acqinfo](#acqinfo)
  * [altformavail](#altformavail)
  * [appraisal](#appraisal)
  * [arrangement](#arrangement)
  * [bibliography](#bibliography)
  * [bioghist](#bioghist)
  * [blockquote](#blockquote)
  * [controlaccess](#controlaccess)
  * [controlnote](#controlnote)
  * [custodhist](#custodhist)
  * [dsc](#dsc)
  * [fileplan](#fileplan)
  * [footnote](#footnote)
  * [index](#index)
  * [legalstatus](#legalstatus)
  * [odd](#odd)
  * [originalsloc](#originalsloc)
  * [otherfindaid](#otherfindaid)
  * [phystech](#phystech)
  * [prefercite](#prefercite)
  * [processinfo](#processinfo)
  * [relatedmaterial](#relatedmaterial)
  * [scopecontent](#scopecontent)
  * [separatedmaterial](#separatedmaterial)
  * [userestrict](#userestrict)

###tbody<a name="tbody"/>
**Content Model:** 
<code>( row )+</code>

**May contain**

  * [row](#row)

**May be contained in**

  * [tgroup](#tgroup)

###term<a name="term"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [localcontrol](#localcontrol)

###tgroup<a name="tgroup"/>
**Content Model:** 
<code>( colspec*, thead?, tbody )</code>

**May contain**

  * [colspec](#colspec)
  * [thead](#thead)
  * [tbody](#tbody)

**May be contained in**

  * [table](#table)

###thead<a name="thead"/>
**Content Model:** 
<code>( row )+</code>

**May contain**

  * [row](#row)

**May be contained in**

  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [dsc](#dsc)
  * [tgroup](#tgroup)

###title<a name="title"/>
**Content Model:** 
<code>( part )+</code>

**May contain**

  * [part](#part)

**May be contained in**

  * [abstract](#abstract)
  * [archref](#archref)
  * [bibref](#bibref)
  * [controlaccess](#controlaccess)
  * [entry](#entry)
  * [event](#event)
  * [indexentry](#indexentry)
  * [item](#item)
  * [namegrp](#namegrp)
  * [p](#p)
  * [physfacet](#physfacet)
  * [ref](#ref)
  * [unittitle](#unittitle)

###titleproper<a name="titleproper"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [seriesstmt](#seriesstmt)
  * [titlestmt](#titlestmt)

###titlestmt<a name="titlestmt"/>
**Content Model:** 
<code>( titleproper+, subtitle*, author*, sponsor* )</code>

**May contain**

  * [titleproper](#titleproper)
  * [subtitle](#subtitle)
  * [author](#author)
  * [sponsor](#sponsor)

**May be contained in**

  * [filedesc](#filedesc)

###todate<a name="todate"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [daterange](#daterange)

###unitdate<a name="unitdate"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [did](#did)

###unitdatestructured<a name="unitdatestructured"/>
**Content Model:** 
<code>( datesingle | daterange | dateset )</code>

**May contain**

  * [datesingle](#datesingle)
  * [daterange](#daterange)
  * [dateset](#dateset)

**May be contained in**

  * [did](#did)

###unitid<a name="unitid"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)

**May be contained in**

  * [did](#did)

###unittitle<a name="unittitle"/>
**Content Model:** 
<code>( TEXT | abbr | emph | expan | foreign | lb | ptr | ref | persname | corpname | famname | geogname | name | occupation | subject | genreform | function | title | date | footnote | num | quote )*</code>

**May contain**

  * TEXT
  * [abbr](#abbr)
  * [emph](#emph)
  * [expan](#expan)
  * [foreign](#foreign)
  * [lb](#lb)
  * [ptr](#ptr)
  * [ref](#ref)
  * [persname](#persname)
  * [corpname](#corpname)
  * [famname](#famname)
  * [geogname](#geogname)
  * [name](#name)
  * [occupation](#occupation)
  * [subject](#subject)
  * [genreform](#genreform)
  * [function](#function)
  * [title](#title)
  * [date](#date)
  * [footnote](#footnote)
  * [num](#num)
  * [quote](#quote)

**May be contained in**

  * [did](#did)

###unittype<a name="unittype"/>
**Content Model:** 
<code>( TEXT )</code>

**May contain**

  * TEXT

**May be contained in**

  * [physdescstructured](#physdescstructured)

###userestrict<a name="userestrict"/>
**Content Model:** 
<code>( head?, ( chronlist | list | table | blockquote | p | userestrict )+ )</code>

**May contain**

  * [head](#head)
  * [chronlist](#chronlist)
  * [list](#list)
  * [table](#table)
  * [blockquote](#blockquote)
  * [p](#p)
  * [userestrict](#userestrict)

**May be contained in**

  * [archdesc](#archdesc)
  * [c](#c)
  * [c01](#c01)
  * [c02](#c02)
  * [c03](#c03)
  * [c04](#c04)
  * [c05](#c05)
  * [c06](#c06)
  * [c07](#c07)
  * [c08](#c08)
  * [c09](#c09)
  * [c10](#c10)
  * [c11](#c11)
  * [c12](#c12)
  * [userestrict](#userestrict)
