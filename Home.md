Welcome to the test-repo wiki!



































options  mprint symbolgen mlogic nonumber nodate nocenter errors=1 ps=max ls=max;

libname orm "/occcntrl/Data Analytics/Users/Anthony/ORM/20151207/OpRisk_NN_2013_2015";


%let lnm=orm ;
%let infctv=orm.corpus_nn_oprisk_2013_2015 (rename=(f1=line_text));

%macro stopword1 (flin= , flout= ,keyw=);

data &flout (drop=&keyw );
   set &flin ;
format &keyw  &formt ;

  if upcase(strip(&keyw))  in 
      ('AND','HAVE','HAD','HAS','BEEN','HAD','WITH','NOT','FOR','DO',
       'ALL','THE','FOR','OUT','COULD','ALSO','ONLY','AM','NO', 'YES',
       'FROM','DUE','THAT','THIS','WILL','DID','DOES','DONE','GET','OF',
       'WERE','WAS','ARE','BUT','CAN','ONE','TWO','ANY','THAN','THEN',
       'WHICH','THERE','INTO','WHEN','WHERE','THEIR','I','AM','A','TO',
       'OTHER','SOME','MUST','WHILE','BETWEEN','THEY','BOTH','IN','ON',
       'END','WHO','SAME','NEW','WHEN','HOWEVER','BE', 'HE', 'IS',
       'IT','SO', 'AS','AN','HIS','HER', 'DOESN', 'IF','WHY','SHE', 'WWW',
       'AT', 'BY','OR','WHAT','OUR','WE', 'YOU', 'THINK',  'THANK',
	   'COM', 'HTTP'
       )   then delete ; 
  if length(&keyw) =1 or strip(&keyw)= ' ' then delete ;
  word=&keyw ;
run;
%mend stopword1 ;


*-------------------------------------------------------;
*   looking for document_id in the body of the article      -Anthony   ;
*-------------------------------------------------------;
DATA c_docid1;
     IF _N_ = 1 THEN RET = PRXPARSE("/([Dd]ocument) \w{25}/");
     *-----Look for one or more digits in a row----;
     RETAIN RET;
     set &infctv ;
     
	 index_row=_n_ ;

     START = 1;
     STOP = LENGTH(line_text);
     CALL PRXNEXT(RET,START,STOP,line_text,POSITION,LENGTH);

     ARRAY X[5] $50.;

     DO I = 1 TO 5 WHILE (POSITION GT 0);
        X[I] = SUBSTR(line_text,POSITION,LENGTH);
        CALL PRXNEXT(RET,START,STOP,line_text,POSITION,LENGTH);
     END;

     KEEP X1-X5 line_text index_row ;
RUN;
*====================================================================;

data c_docid2 (drop= line_text 
                     index_row )
     c_docid3 (drop= index_last 
                     index_first 
                     nm_recs 
                     doc_id 
                     doc_date)                                         
     ;
   set c_docid1 (drop= x2 - x5) ;

  format doc_date mmddyy10. 
         doc_id     $35. 
         ;

  if x1 ne ' ' then do;
      index_last= _n_  ; 
      index_first= lag(index_last + 1) ;
      if index_first=. then index_first= 1 ;
      nm_recs = index_last - index_first + 1 ;
      doc_id = strip(line_text) ;
      doc_date= input(substr(doc_id,18,8), yymmdd8.) ;
      output c_docid2 ;
  end; 
  output c_docid3 ;  
  drop x1 ;
run;



data c_docid2_2 ;
   set c_docid2  ;
  do i=index_first to index_last ;
     output;
  end;
  drop i ;
run;

data c_docid4 ;   
   set c_docid3 ;
   set c_docid2_2 ;    
run;

*-------------------------------------------------------
        looking for title in the body of the article    -Anthony
-------------------------------------------------------;
Data c_title1 (keep= x1 line_text  doc_id INDEX_ROW)
     c_count  (keep=doc_id  doc_count
               where=(doc_count ne .))
     ;
      if _n_ = 1 then pattern = prxparse("/^\d{1,} words$/");
      retain pattern;

      set c_docid4;
        
      start = 1;
      stop = length(line_text);

      call prxnext(pattern, start, stop, line_text, position, length);

      array x[2] $50.;

      do i = 1 to 2 while(position gt 0);
         x[i] = "Y";                  
         call prxnext(pattern, start, stop, line_text, position, length);
      end;

	  if x1='Y' then do;
         doc_count_ch=scan(line_text,1) ;
		 doc_count=input(doc_count_ch,8. );
	  end;

run;

proc sort data=c_title1;
   by doc_id ;
run;

DATA c_DOC_ID_FRST (KEEP=NN)
     c_POINT_WRDS (KEEP=DOC_ID MM );
   SET c_title1 ;
     BY DOC_ID ;

  IF FIRST.DOC_ID THEN DO;
      NN = INDEX_ROW ;
	  OUTPUT c_DOC_ID_FRST;
  END;  

  IF X1 ='Y' THEN DO;
     MM = INDEX_ROW ;
     OUTPUT c_POINT_WRDS ;
  END;
RUN;

DATA c_DOC_ID_FRST_POINT_WRDS ;
   SET c_DOC_ID_FRST ;
   SET c_POINT_WRDS ;
RUN;

DATA c_title1_1 (DROP=NN );
   MERGE c_title1 (DROP=X1 IN=A )
         c_DOC_ID_FRST_POINT_WRDS (IN=B);
	   BY DOC_ID ; 

 IF A AND B ;  
 IF INDEX_ROW GE NN AND INDEX_ROW LT MM THEN DO;
    OUTPUT;	
 END;   
RUN;

PROC SORT DATA= c_title1_1;
   BY DOC_ID
      DESCENDING INDEX_ROW  ;
RUN;

DATA c_title2 (KEEP=DOC_ID DOC_TITLE MM) ;
   SET c_title1_1 ;
      BY DOC_ID 
         DESCENDING INDEX_ROW ;
 FORMAT DOC_TITLE $2000.  ;
 RETAIN DOC_TITLE ;

 IF FIRST.DOC_ID THEN DO;
      DOC_TITLE=strip(LINE_TEXT);
 END;
 ELSE DO;
     DOC_TITLE=strip(LINE_TEXT)||' '||strip(DOC_TITLE);
 END;
 IF LAST.DOC_ID THEN  OUTPUT;    
RUN; 

proc sql noprint;
   create table c_title3 as
     select c.* ,
            d.doc_count
       from 
            ( select b.* ,
                     a.doc_title,
					 A.MM
                from c_title2 a right join c_docid4 b 
                     on  a.doc_id = b.doc_id  ) c,
            c_count  d
	   where c.doc_id = d.doc_id
       order by index_row
      ;
quit;



*====================================================================;
*--------------------------------------------------
paragraph
---------------------------;

data c_prgrf1 ;
   set c_title3 ;          
 if line_text = " " then break = 1;
 else break = 0;
run;

proc sort data=c_prgrf1 ; 
   by doc_id 
      index_row; 
run;

data c_prgrf2 (drop=break)
     C_PRGPH (KEEP=DOC_ID PARAGRAPH LINE_TEXT INDEX_ROW PNT MM) ;
   set c_prgrf1 ;
     by doc_id ;

  RETAIN PNT ;
  if first.doc_id  then  paragraph = 0;
  else paragraph + break;

  IF INDEX_ROW  =  MM THEN PNT=PARAGRAPH +1;
  OUTPUT c_prgrf2;
  
  IF PNT=PARAGRAPH THEN DO;
      IF   INDEX_ROW  LT  MM  THEN DELETE;
      OUTPUT C_PRGPH; 
  END;
run;

PROC SORT DATA=C_PRGPH ;
   BY DOC_ID
      DESCENDING INDEX_ROW
	  ;
RUN;

DATA C_PRGPH_2 (KEEP=DOC_ID DOC_INTRO );
   SET C_PRGPH ;
      BY DOC_ID
         DESCENDING INDEX_ROW
	     ;
 RETAIN DOC_INTRO ;
 FORMAT  DOC_INTRO $3000. ;
 
 IF FIRST.DOC_ID THEN DO;
      DOC_INTRO=STRIP(LINE_TEXT);
 END;
 ELSE DO;
     DOC_INTRO=STRIP(LINE_TEXT)||' '||STRIP(DOC_INTRO);
 END;
 IF LAST.DOC_ID THEN   OUTPUT; 
RUN;

PROC SQL NOPRINT ;
   CREATE TABLE C_PRGPH_3 (DROP=PNT MM)AS
        SELECT A.* ,
	           B.DOC_INTRO
		 FROM c_prgrf2 A ,
              C_PRGPH_2  B
         WHERE A.DOC_ID = B.DOC_ID
		 ORDER BY INDEX_ROW
		 ;
QUIT;

*====================================================================;
proc sort data=C_PRGPH_3 out=&lnm..c_factiva_structured ;
  by index_row;
run; 
*====================================================================;


*-------------------------------------------------------
     --------------CLEANING PROCESS---------
     replace with space punctuation and all digits,
     compress ' 
     write record for each word in the record           
*-------------------------------------------------------;

data  c_c1 ;
   set  &lnm..c_factiva_structured  ;  

  desc3 = strip(compress(COMPBL(strip(translate(COMPBL(strip(TRANSLATE(lowcase(line_text),' ',
         '©,.1234567890/;:?¿!@#$%^&*£()_+-=~`{}[]\|<>"' ))),' ','"'))),'0D0A'x  ,'c'));
  line_text2=compress(strip(desc3),"'") ;

  drop desc3 ;
run;

data c_c2;
   set c_c1 ;
  format w   $300.  ;

  if line_text2=' ' then do;
     w=' ';  
     output; 
  end;
  else if line_text2 ne ' ' then do;
     cnt1=count(substr(line_text2,1,length(line_text2)),' ') +1 ; 
     do i=1 to cnt1;
        w=strip(scanq(line_text2,i,' '));  
        output;     
     end; 
  end;
  drop i cnt1 ;
run;

*----------------------------------------------------
calculate format for the word from entire file
---------------------------------------------------;
proc sql noprint;
   select  '$'||strip(put(max(length(strip(w))),8.))||'.' into :formt 
     from c_c2 ;
quit; 
%put &formt ;    

*----------------------------------------------
    remove words we have no interest in 
    and words with length=1 or word=' '
-----------------------------------------------;
%stopword1 (flin=c_c2 , flout=c_c5 ,keyw=w);



*----------------------------------------------------
calculating order for each word in the record 
         and order for each word in the article
-----------------------------------------------------;
proc sort data= c_c5 ;
   by index_first 
      index_row ;
run;

data c_c6 (drop=index_first index_last ) ;
   set c_c5 ;
      by index_first 
         index_row
         ;
  if first.index_first then index_word=1;
  else index_word + 1; 
run;


data &lnm..c_Factiva_Parsed;
   set c_c6;
run;

/*==========================================================
fixing files by Anthony request-ONE TIME FIX
==========================================================*/
data frx.C_FACTIVA_PARSED ;
   set frx.C_FACTIVA_PARSED ;

if doc_id = 'Document NFLK000020140624e725003eg' then doc_date = '02feb2011'd; 
else   doc_date = doc_date ;             
run;

data frx.C_FACTIVA_STRUCTURED ;
   set frx.C_FACTIVA_STRUCTURED ;

if doc_id = 'Document NFLK000020140624e725003eg' then doc_date = '02feb2011'd; 
else   doc_date = doc_date ;             
run;
/*==============================================================*/



**********************************************************************;
replace R program with new process to create Word_stem
**********************************************************************;



%put Compiling SasPorter1Stemmer macro ... ;

/* Porter1 stemmer written in base SAS*/
/* based on algorithm in <http://tartarus.org/~martin/PorterStemmer/def.txt>*/
/*	and multiple adapted versions in <http://tartarus.org/~martin/PorterStemmer/> */
/**/
/*part 1: preliminaries*/
/*part 2: auxiliary macros*/
/*part 3: main steps macros*/
/*part 4: suffix lists (by step) */
/*part 5: MAIN MACRO */

/* first read this file, then call up MAIN MACRO with appropriate replacements*/
/* 		for the four parameters, i.e., : */
/* %sasporter1stemmer(indataset,outdataset,word2stem,stemmedword) ;*/

/* (part 1 of 5) PRELIMINARIES */
%let stemmermaxlength = 100 ;

/* (part 2 of 5) AUXILIARY MACROS */

* splits word into stem and sufx after character in "rposition" ;
%macro stemsufx(stemwordin,stemposition) ;
	length stem sufx $ &stemmermaxlength ;
	stem = "" ;
	sufx = "" ;
	if &stemposition lt 1 then sufx = &stemwordin ;
	else do ;
		stem = compress( substr( &stemwordin,1,min( &stemposition,length(&stemwordin) ) ) ) ;
		if &stemposition lt length(&stemwordin) then sufx = compress( substr(&stemwordin,&stemposition+1) ) ;
	end ;
%mend stemsufx ;

* "consflag" = 1 if vowel, 0 if not for letter in position "pos" in word "conswordin" ;
%macro cons(conswordin,pos,consflag) ;
&consflag = 1 ;
if indexc(substr(&conswordin,&pos,1),'aeiouy') then &consflag = 0 ;
if &pos eq 1 and substr(&conswordin,&pos,1) eq "y" then &consflag = 1 ;
else if &pos gt 1 and substr(&conswordin,&pos,1) eq "y" then do ;
	if indexc(substr(&conswordin,&pos-1,1), 'aeiou') then &consflag = 1 ;
	end ;
%mend cons ;

* returns "longwordout" where vowels are v and consonants are c ;
%macro cvlong(longwordin,longwordout) ;
length &longwordout $ &stemmermaxlength  ;
&longwordout = "" ;
do h = 1 to length(&longwordin) ;
	%cons(&longwordin,h,wcv) ;
	if wcv then &longwordout = trim(&longwordout)||"C" ;
	else &longwordout = trim(&longwordout)||"V" ;
	end ;
&longwordout = upcase(&longwordout) ;
drop h wcv ;
%mend cvlong ;

* returns "shortwordout" where vowel(or groups) are v (similarly for consonants and c) ;
%macro cvshort(shortwordin,shortwordout) ;
length &shortwordout $ &stemmermaxlength  ;
&shortwordout = "V" ;
do h = 1 to length(&shortwordin) ;
	%cons(&shortwordin,h,xcv) ;
	if h eq 1 and xcv then &shortwordout = "C" ;
	if h gt 1 then do ;
		cur = substr(&shortwordout,length(&shortwordout),1) ;
		if cur = "V" and xcv then &shortwordout = trim(&shortwordout)||"C" ;
		else if cur = "C" and not xcv then &shortwordout = trim(&shortwordout)||"V" ;
		end ;
	end ;
&shortwordout = upcase(&shortwordout) ;
drop h cur xcv ;
%mend cvshort ;

* returns number of "VC" (or "measure" of word) as "mseq" ;
%macro mseq(mseqwordin) ;
%cvshort(&mseqwordin,cvwordshort) ;
x = length(cvwordshort) ;
if substr(cvwordshort,1,1) eq "C" then x = x-1 ;
if substr(cvwordshort,length(cvwordshort),1) eq "V" then x = x-1 ;
mseq = max(0,x/2) ;
drop x cvwordshort ;
%mend mseq ;

* vowelflag = 1 if at least one vowel in "vowelwordin" ;
%macro vowelinstem(vowelwordin,vowelflag) ;
&vowelflag = 0 ;
%cvlong(&vowelwordin,xout) ;
if index(xout,"V") gt 0 then &vowelflag = 1 ;
drop xout ;
%mend vowelinstem ;

* doublec = 1 if last two letters of "dwordin" are consonants and the same ;
%macro doublec(dwordin,dpos) ; * see -- dpos >= 2 ;
doublec = 0 ;
%cons(&dwordin,&dpos,dcv) ;
if &dpos ge 2
	and dcv
	and substr(&dwordin,&dpos,1) eq substr(&dwordin,(&dpos-1),1)
	then doublec = 1 ;
drop dcv ;
%mend doublec ;

/* looks for c-v-c pattern at end of word (and where second c is not w,x or y)  */
%macro cvcminuswxy(cvcmwordin,cvcmpos,cvcmflag);
&cvcmflag = 0 ;
if &cvcmpos ge 3 then do ;
	xword = compress(substr(&cvcmwordin,(&cvcmpos-2),3)) ;
	%cvlong(xword,xcvc) ;
	if compress(xcvc) = "CVC"
		and indexc(substr(xword,3,1),'wxy') eq 0
		then &cvcmflag = 1 ;
	end;
drop xword xcvc ;
%mend cvcminuswxy ;

/* looks at end of word and tests for match with "estring" */
%macro ends(endswordin,estring,endsflag) ;
&endsflag = 0 ;
if length(&endswordin) ge length("&estring") then do ;
	if substr(&endswordin,max(0,length(&endswordin) - length("&estring") + 1)) eq "&estring" then &endsflag = 1 ;
	end ;
%mend ends;

* replace end of word with string "instring" ;
%macro replaceafter(replacewordin,instring,inpos,replacewordout) ;
	&replacewordout = compress( substr(&replacewordin,1,&inpos)||"&instring" ) ;
%mend replaceafter  ;


/* (part 3 of 5) MAIN STEPS MACROS */

* step1a macro ;
%macro step1a(inword, outword, instring, outstring) ;
step1adone = 0 ;
%let m=0 ;
%do %while(%scan(&instring,&m+1,%str( )) ne %str( )) ;
	%let instringx  = %scan(&instring, &m+1,%str( )) ;
	%let outstringx = %scan(&outstring,&m+1,%str( )) ;
	%if &outstringx eq x %then %let outstringx = ;
	if not step1adone then do ;
		%ends(&inword,&instringx,ends1a) ;
		if ends1a then do ;
			step1adone = 1 ;
			%replaceafter(&inword,&outstringx,length(&inword)-length("&instringx"),&outword) ; 	
			end ;
		end ;
	%let m = %eval(&m+1) ;
	%end ;
drop step1adone ends1a ;
%mend step1a ;
*;

* step1b macro ;
%macro step1b(inword, outword) ;
step1bdone = 0 ;
step1bsuccess = 0 ;
if not step1bdone then do ;
	%stemsufx(&inword,length(&inword)-3) ;
	if sufx = "eed" then do ;
		step1bdone = 1 ;
		%mseq(stem) ;
		if mseq then &outword = compress(stem)||"ee" ;
		end ;
	end ;

if not step1bdone then do ;
	%stemsufx(&inword,length(&inword)-3) ;
	if sufx = "ing" then do ;
		step1bdone = 1 ;
		%vowelinstem(stem,stemflag_ing) ;
		if stemflag_ing then do ;
			&outword = compress(stem) ;
			step1bsuccess = 1 ;
			end ;
		end ;
	end ;

if not step1bdone then do ;
	%stemsufx(&inword,length(&inword)-2) ;
	if sufx = "ed" then do ;
		step1bdone = 1 ;
		%vowelinstem(stem,stemflag_ed) ;
		if stemflag_ed then do ;
			&outword = compress(stem) ;
			step1bsuccess = 1 ;
			end ;
		end ;
	end ;

if step1bsuccess then do ;
	substep1b = 0 ;
	%stemsufx(&outword,length(&outword)-2) ;
	if sufx = "at" and not substep1b then do ;
		&outword = compress(stem)||"ate" ;
		substep1b = 1 ;
		end ;
	if sufx = "bl" and not substep1b then do ;
		&outword = compress(stem)||"ble" ;
		substep1b = 1 ;
		end ;
	if sufx = "iz" and not substep1b then do ;
		&outword = compress(stem)||"ize" ;
		substep1b = 1 ;
		end ;
	if not substep1b then do ;
		%doublec(&outword,length(&outword) ) ;
		if doublec and indexc(substr(&outword,length(&outword)),'lsz') eq 0 then do ;
			substep1b = 1 ;
			&outword = substr(&outword,1,length(&outword)-1) ;
			end ;
		end ;
	if not substep1b then do ;
		%mseq(&outword) ;
		%cvcminuswxy(&outword,length(&outword),stemflag_cvc);
		if mseq eq 1 and stemflag_cvc then &outword = compress(&outword)||"e" ;
		end ;
	end ;
%mend step1b ;

* macro for steps 2 to 4 ;
%macro steps2to4(inword, outword, instring, outstring, m) ;
stepdone = 0 ;
%let n=0 ;
%do %while(%scan(&instring,&n+1,%str( )) ne %str( )) ;
	%let instringx  = %scan(&instring, &n+1,%str( )) ;
	%let outstringx = %scan(&outstring,&n+1,%str( )) ;
	%if &outstringx eq x %then %let outstringx = ;
	if not stepdone then do ;
		%stemsufx(&inword,length(&inword) - length("&instringx")) ;
		if sufx = "&instringx" then do ;
			stepdone = 1 ;
			%mseq(stem) ;
			if mseq gt &m then do ;
				%replaceafter(&inword,&outstringx,length(&inword)-length("&instringx"),&outword) ; 	
				end ;
			end ;
		end ;
	%let n = %eval(&n+1) ;
	%end ;
%mend steps2to4 ;


/* (part 4 of 5) LIST OF SUFFIXES MACRO */
%macro suffixlists4stemmer ;
%global step1ainlist step1aoutlist step2inlist step2outlist
 step3inlist step3outlist step4inlist step4outlist ;
%*;
%let step1ainlist  = sses ies ss s ;
%let step1aoutlist = ss   i   ss x ;
%let step2inlist   = ational fulness iveness ization ousness biliti tional alism aliti ation entli iviti
  ousli alli anci ator enci izer logi bli eli ;
%let step2outlist  = ate ful ive ize ous ble tion al al ate ent ive ous al ance ate ence ize log ble e ;
%let step3inlist   =  icate ative alize iciti ical ful ness ;
%let step3outlist  = ic x al ic ic x x ;
%let step4inlist   = ement able ance ence ible ment ant ate ent ism iti ive ize ous al er ic ou ;
%let step4outlist  = x x x x x x x x x x x x x x x x x x ;
%mend suffixlists4stemmer ;



/****************** (part 5 of 5) MAIN PROGRAM MACRO ***************************/

%macro sasporter1stemmer(indataset,outdataset,word2stem,stemmedword) ;
%suffixlists4stemmer ;
data &outdataset ;
	set &indataset   ;
	&stemmedword = lowcase(&word2stem) ;
	%* ;
if length(&stemmedword) gt 2 then do ;
	%* steps 1a, 1b ;
		%step1a(&stemmedword, &stemmedword, &step1ainlist, &step1aoutlist) ;
		%step1b(&stemmedword, &stemmedword) ;
	%* step 1c ;
		%stemsufx(&stemmedword,length(&stemmedword)-1) ;
		%vowelinstem(stem,stemflag_y) ;
		if sufx eq "y" and stemflag_y then &stemmedword = compress(stem)||"i" ;
	%* step 2, 3, 4 ;
		%steps2to4(&stemmedword, &stemmedword, &step2inlist, &step2outlist, 0) ;
		%steps2to4(&stemmedword, &stemmedword, &step3inlist, &step3outlist, 0) ;
		%steps2to4(&stemmedword, &stemmedword, &step4inlist, &step4outlist, 1) ;
		%* step 4: "ion" exception ;
		if not stepdone then do ;
			%stemsufx(&stemmedword,length(&stemmedword)-3) ;
			%mseq(stem) ;
			if sufx eq "ion" and mseq gt 1 and indexc(substr(stem,length(stem)),'st') gt 0
				then &stemmedword = stem ;
			end ;
	%* step 5a ;
		%stemsufx(&stemmedword,length(&stemmedword)-1) ;
		%mseq(stem) ;
		if mseq gt 1 and sufx eq "e" then &stemmedword = stem ;
		if mseq eq 1 then do ;
			%cvcminuswxy(stem,length(stem),stemflag_5a);
			if sufx eq "e" and not stemflag_5a then &stemmedword = stem ;
			end ;
	%* step 5b ;
		%stemsufx(&stemmedword,length(&stemmedword)-1) ;
		%mseq(stem) ;
		if mseq gt 1 and sufx eq "l" and substr(stem,length(stem),1) eq "l"
			then &stemmedword = stem ;
	%*;
	end ;
	drop stemflag: mseq stem sufx step1bdone step1bsuccess substep1b doublec stepdone ;
run  ;
%mend sasporter1stemmer ;



%sasporter1stemmer (oprisk.C_FACTIVA_PARSED,oprisk.c_FACTIVA_PARSED_STEM,word,word_stem) ;


/*!!!!!!!-----because of new process this step must be comment out----start-*/
%macro donotrun;
/*=======================================================
Anthony processes create file frx.FACTIVA_PARSED_STEM_TEMP
that has variable word_stem based on word and this file is
used in the process

1. &lnm..c_FACTIVA_PARSED_STEM
=========================================================*/
data &lnm..c_FACTIVA_PARSED_STEM (rename=(word=word_orig));
 format doc_date weekv5. ;
   set  &lnm..c_FACTIVA_PARSED ;
   set &lnm..FACTIVA_PARSED_STEM_TEMP (keep=word_stem);   
run;
%mend donotrun;
/*!!!!!!!-----because of new process this step must be comment out----end-*/




/*=======================================================
2. remove stop words again
3. create phrase with factiva_parsed_fixed_new
4. create the metrics with prased_fixed and phrase
=========================================================*/

%stopword1 (flin=&lnm..c_FACTIVA_PARSED_STEM , flout=c_f1 , keyw= word_stem);

data &lnm..c_FACTIVA_PARSED_STEM (rename=(word=word_orig));
  set &lnm..c_FACTIVA_PARSED_STEM;
run;


*---------------------------------------------------------------------
creating phrase from word_fix and next word_fix in the same article,
last word_fix does not have next word_fix and phrase for it is set to missing
----------------------------------------------------------------------;

proc sort data=c_f1 ;
   by doc_id
      descending index_word ;
run;
data c_f2;
   set c_f1  ;
     by doc_id
        descending index_word  ;
  phrase=strip(word)||' '|| strip(lag(word));
  if first.doc_id then phrase=' ';
run;
proc sort data=c_f2;
   by index_row 
      index_word;
run; 

/*====================factiva phrase scoring==================*/

data &lnm..c_factiva_phrase (drop=score1 score2 score3)
     &lnm..c_factiva_phrase_score; 
   set c_f2;
  format  score1 score2 score3   8.2 ;
	
  Score1 = 100*2/paragraph*10/index_word;
  Score2 = 100*2/(paragraph+1)*10/index_word;
  Score3 = 100*10/index_word;

  wk_ch=put(doc_date,weekv5.) ;
run;
           
proc freq data=&lnm..c_factiva_phrase noprint;
    tables
	     phrase
	/list missing out=fr_phrase_only (drop=PERCENT where=(phrase ne ' ')) ;
run;
 
proc sql noprint;
   
   create table c_factiva_phrase_scr_cnt as 
       select distinct a.wk_ch,
              a.phrase,
			  sum(a.score1) as phrase_score1 format 8.2 , 
			  sum(a.score2) as phrase_score2 format 8.2 , 
			  sum(a.score3) as phrase_score3 format 8.2 ,
			  count(a.phrase) as count 
		 from &lnm..c_factiva_phrase_score a
		 group by a.wk_ch,
                  a.phrase
				  ;	  
quit;
 

/*=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-
               moving avg
=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-*/
data c_factiva_phrase_fxd1 ;
   set &lnm..c_factiva_phrase_score ;
run;


/*----------------------weekly-------------------*/ 

data c_dtfix;
   set c_factiva_phrase_fxd1;
 format doc_date_wk weekv5.;
 doc_date_wk = doc_date;  
 wk_ch=put(doc_date,weekv5.) ; 
run;

proc freq data= c_dtfix noprint ;
   tables       
         wk_ch * word 
        /list missing out= c_count_weekch_word_only ;
run; 
*113827 ;
/*
data test;
  set c_count_weekch_word_only (where=(count=0));
run;  =0;

proc freq data= &lnm..c_factiva_phrase noprint ;
   tables       
         wk_ch * word 
        /list missing out= c_count_weekch_word_only_test ;
run; =113827;
*/


proc sql noprint ;
create table words_score /*c_count_weekch_word_scr*/ as
      select distinct wk_ch ,
             word ,
             sum(score1) as wk_score1 format 8.2,
             sum(score2) as wk_score2 format 8.2,
             sum(score3) as wk_score3 format 8.2 
	    from c_dtfix
		group by wk_ch ,
                 word 
        ;
quit;
*113,827;
proc sql noprint;
   select min(wk_ch),max(wk_ch) into :minwk  , :maxwk 
      from c_dtfix ;

   create table frm_ch as 
      select min(wk_ch) as minwk ,
             max(wk_ch) as maxwk  
	    from c_dtfix
        ;
   create table frm as 
      select min(doc_date_wk) as minwk  format weekv5. ,
             max(doc_date_wk) as maxwk  format weekv5.
		from c_dtfix
        ;
   create table words as
      select distinct word 
	    from c_dtfix
        ;
   
quit;
%put &minwk   &maxwk ; 
 *113827 rows and 5 columns;
/*------
proc sort data=words_score   nodupkey
           out=words_score_dd_test;
   by wk_ch 
      word ;
run;
-------*/

***************************************************;

data week_all (keep=wk wk_ch);
  format wk   weekv5. ;
   set frm ;

  do i=minwk to  maxwk ;
    wk=i;
	wk_ch=put(wk,weekv5.) ;
	output;
  end;
run;

proc sort data=week_all nodupkey;
   by wk_ch ;
run;   

proc sql noprint;
   create table c_count_weekchall_wordall as
        select  a.wk_ch ,
		        wk ,
                word 
          from  week_all a ,
                words  b
          order by wk_ch ,
                 word
            ;
 quit;
/*
 proc sql noprint;
   create table c_count_weekchall_wordall_scr as
        select a.wk_ch ,
		       a.wk ,
               a.word ,
			   b.wk_score1 ,
			   b.wk_score2 ,
			   b.wk_score3
		  from c_count_weekchall_wordall a left join words_score b
		     on  a.wk_ch=b.wk_ch
                and a.word=b.word 
		  order by 
                 wk_ch ,
                 word
			 ;
quit;
*/
data c_count_weekchall_wordall_scr;
   merge c_count_weekchall_wordall (in=a keep=wk_ch wk word)
         words_score (in=b ) ;
	 by wk_ch
	    word
		;
if a then do;
   if wk_score1=. then wk_score1=0 ;
   else wk_score1=wk_score1 ;

   if wk_score2=. then wk_score2=0 ;
   else wk_score2=wk_score2 ;

   if wk_score3=. then wk_score3=0 ;
   else wk_score3=wk_score3 ; 
end;
run;
*****************************************************;


data &lnm..c_weekchall_wordall_scr ;
   set /*c_weekchall_wordall_scr*/ c_count_weekchall_wordall_scr ;
run;


data &lnm..c_count_weekchall_wordall_scr ;    
   merge &lnm..c_weekchall_wordall_scr (in=a)
         c_count_weekch_word_only  (in=b keep=wk_ch word count)
        ;
	 by wk_ch
	    word ;
  if a then do;
     wk=input(wk_ch,weekv5.) ;
     if a and b then count=count;
	 else count=0;	 
  end;
run;
  /*
proc sort data=frx.C_FACTIVA_PARSED_STEM out=tt ;
   by word_stem 
      ;
run;
*/
proc sort data=&lnm..c_count_weekchall_wordall_scr
          out=c_cnt_weekch_word_scr_srted;
   by word
      wk_ch ;
run;


%macro movavg1 (flmovavg= , flout= , mov= , newvar= , var=);  
PROC EXPAND data=&flmovavg
             out=&flout ;
   id wk ;
   by &var ;
   convert count=mean / transformout=(movave &mov) ;
RUN;   

data &flout._1;
   set &flout ;
 format &newvar 8.2 ;

 if round( mean,0.01) = -0.00 then &newvar= 0 ;
 else &newvar=mean;

 if count gt &newvar then fl_&newvar=1;
 else fl_&newvar=0;

 drop mean ;
run;
%mend movavg1 ;

%movavg1 (flmovavg=c_cnt_weekch_word_scr_srted, flout=c_exp_week4 , mov=4 , newvar=movavg4,var=word);
%movavg1 (flmovavg=c_cnt_weekch_word_scr_srted, flout=c_exp_week8 , mov=8 , newvar=movavg8,var=word);
%movavg1 (flmovavg=c_cnt_weekch_word_scr_srted, flout=c_exp_week12 , mov=12 , newvar=movavg12,var=word);

data &lnm..c_word_avg;
   set c_exp_week4_1;
   set c_exp_week8_1;
   set c_exp_week12_1;
run;

%macro pct_chng0 (flin=, v1=, keyw=);
data &lnm..c_factiva_metrics_&keyw 
     &lnm..c_factiva_metrics_&keyw._lift
     ;
   set &flin ;  
  format  diff percent10. ; 

  count_prev=lag(count) ;
  if _n_ =1 then count_prev=0 ;

  if      count_prev   =0 and count ne 0 then diff = 1 ;
  else if count_prev ne 0 and count  = 0 then diff = -1 ;
  else if count_prev =  0 and count  = 0 then diff = 0 ;
  else if count_prev ne 0 and count ne 0 then diff =(count - count_prev)/count_prev ;

  if dif(count) > 0 then do;
     count_dif_flag = 1 ;
	 output &lnm..c_factiva_metrics_&keyw._lift ;
  end;
  else count_dif_flag = 0 ;

  drop count_prev ;
  output &lnm..c_factiva_metrics_&keyw  ;
run;    

proc sort data=&lnm..c_factiva_metrics_&keyw ;
   by &keyw
      &v1 
      descending count ;
run;

proc sort data=&lnm..c_factiva_metrics_&keyw._lift ; 
   by &keyw
      &v1 ;
run;

%mend pct_chng0 ;

%pct_chng0 (flin=&lnm..c_word_avg, v1=wk_ch, keyw= word) ;
*3,283,264;


*================================================================
    testing list from anthony
Fx, forex, foreign, exchang, currenc, rate, rig, manipul
==================================================================;


data flup.check_list_exac ; 
   set &lnm..c_factiva_metrics_word_lift ; 

  if word in ('fx', 'forex', 'foreign', 'exchang', 'currenc', 'rate', 'rig', 'manipul')
  then output  ;
run ;

/*==============================================================
                   phrase
==============================================================*/


PROC SQL noprint ;
   create table c_factiva_phraseall_weeksall as 
        select a.phrase,
               b.wk_ch 
		  from fr_phrase_only  a ,
               week_all_dd  b
         ;

QUIT;
*47761840 ; 
proc sql noprint;
   create table &lnm..c_factiva_phrase_metrics as
        select b.wk_ch ,
               b.phrase ,
			   a.count ,
		       a.phrase_score1 ,
			   a.phrase_score2 ,
			   a.phrase_score3
		 from c_factiva_phraseall_weeksall b left join c_factiva_phrase_scr_cnt a
		      on a.phrase=b.phrase and b.wk_ch = a.wk_ch
			  ;
quit;
data &lnm..c_factiva_phrase_metrics ;
   set &lnm..c_factiva_phrase_metrics ;

  wk=input(wk_ch,weekv5.) ;

  if count=. then count=0 ;
  else count=count;

  if phrase_score1=. then phrase_score1=0;
  else phrase_score1=phrase_score1;

  if phrase_score2=. then phrase_score2=0;
  else phrase_score2=phrase_score2;

  if phrase_score3=. then phrase_score3=0;
  else phrase_score3=phrase_score3;
run;

proc sort data=&lnm..c_factiva_phrase_metrics 
          out=c_factiva_phrase_metrics ;
	by phrase
	   wk_ch ;
run;

%movavg1 (flmovavg=c_factiva_phrase_metrics , flout=c_phr_week4 , mov=4 , newvar=movavg4 , var=phrase);
%movavg1 (flmovavg=c_factiva_phrase_metrics , flout=c_phr_week8 , mov=8 , newvar=movavg8 , var=phrase);
%movavg1 (flmovavg=c_factiva_phrase_metrics , flout=c_phr_week12 , mov=12 , newvar=movavg12 , var=phrase);

data &lnm..c_phrase_avg;
   set c_phr_week4_1;
   set c_phr_week8_1;
   set c_phr_week12_1;
run;

%pct_chng0 (flin=&lnm..c_phrase_avg, v1=wk_ch, keyw= phrase);
*proc setinit;


*******************************************************
========================================================;

*-----------compare ds from proc expand------;
data d_expand (drop=movavg4);
  set frx.C_WORD_AVG (keep=word wk_ch movavg4 count
                      ) ;
  av=round(movavg4,.01) ;
run;

*------------------------------------------------;
proc sort data=frx.c_count_weekchall_wordall_scr
           out=word_by_w_wk;
  by word
     wk_ch ;
run;

%let n = 4;

data ma_w_4 (drop=last&n);
   set word_by_w_wk  ;
     by word ;

  retain count_sum 0;

  if first.word then do;
    cnt= 0;
    count_sum= 0 ;
  end;

  cnt+1;
  last&n=lag&n(count);

  if cnt gt &n then count_sum=sum(count_sum,count,-last&n);
  else count_sum=sum(count_sum,count);

  if cnt ge &n then mov_aver=count_sum/&n;
  else mov_aver=count_sum/cnt;

run;

data ma  (drop=mov_aver);
   set ma_w_4 (keep=word wk_ch mov_aver count) ;
   av=round(mov_aver,.01) ;
run;
proc compare base=d_expand compare=ma ;
run;
*=====================================================
***************************************************;

%macro movavg2 (flmovavg= , flout= , n= , var=);
proc sort data=&flmovavg
     out=&flout;
  by &var
     wk_ch ;
run;

data  &flout._movavg (drop=last&n);
   set &flout  ;
     by &var ;

  retain count_sum 0;

  if first.&var then do;
    cnt= 0;
    count_sum= 0 ;
  end;

  cnt+1;
  last&n=lag&n(count);

  if cnt gt &n then count_sum=sum(count_sum,count,-last&n);
  else count_sum=sum(count_sum,count);

  if cnt ge &n then movavg&n =count_sum/&n;
  else movavg&n =count_sum/cnt;

run;
%mend movavg2 ;
%movavg2  (flmovavg=&lnm..c_count_weekchall_wordall_scr,
                flout=word_by_w_wk ,
                n=4 ,
                var=word);




 **********************************************************************************************
1)	Time elapsed between occurrences of high value words
	a.	From first occurrence of the word
	b.	Between current and previous occurrence of the word
2)	Summary of number of occurrences (cumulative total) as of a particular week such as:
	a.	 As of week / date 1 – occurred 5 times
	b.	As of week / date 2 – occurred 10 times etc.
3)	Percent that single week makes as a percent of running total through that week such as:
	a.	 If cumulative total is 10 and that week was 5, this week would be 50% of total as of that week

4)  join them back onto the master file
    /occcntrl/Data Analytics/Projects/Text_Analytics/Phase_2/Cluster/factiva_master_file.sas
    create a new one called "factiva_master_file1"
************************************************************************************************
 Sofiya Vilenskaya |10/05/15| 
**************************************************************************;


options  mprint symbolgen mlogic nonumber nodate nocenter errors=1 ps=max ls=max;

libname frx "/occcntrl/Data Analytics/Users/Sofiya/Text_Analytics/Factiva_Forex"  ; 
libname out1 "/occcntrl/Data Analytics/Projects/Text_Analytics/Phase_2/Cluster";
%let lnm1=frx ;   
%let lnm2=out1 ;
**********************************************************************
   VERSION 1 - ALL STATS ARE CREATED USING BASE 
              /occcntrl/Data Analytics/Users/Sofiya/Text_Analytics/Factiva_Forex/
              c_count_weekchall_wordall_scr.sas7bdat
*******************************************************************;

*--------------------------------------------------------------------------------------;
*----- Time elapsed between occurrences of high value words           -----------------;
*--------------------------------------------------------------------------------------;
data test0;
   set &lnm1..c_count_weekchall_wordall_scr (where=(word='aa'));
run;
data test00;
   set &lnm1..C_FACTIVA_STRUCTURED (where=(word='aa'));
run;
proc sort data= &lnm1..c_count_weekchall_wordall_scr (keep=word count wk_ch wk
                                                    where=(count ne 0))    
		  out=t1;
   by word
      wk_ch;
run;
*from 3,283,264 to 113,827;

data t2 (keep=word wk wk_ch count time_interval time_interval_from1st);
   set t1 ;
     by word
        wk_ch;

  retain wk_ch_first wk_first;

  wk_prev=lag(wk);
  
  if first.word then do;
     wk_prev=. ;
     cnt_first=1;
     wk_ch_first=wk_ch ;
	 wk_first=wk ;
	 time_interval=0;
	 time_interval_from1st=0;
  end;
  else do;
     cnt_first=0;	 
	 time_interval=wk - wk_prev ;
     time_interval_from1st= wk - wk_first ;
  end;   
run;
 *=113,827;

*--------------------------------------------------------------------------------------;
*-----Summary of number of occurrences (cumulative total) as of a particular week -----;
*--------------------------------------------------------------------------------------;
proc sql noprint;
   create table cum_tot_wkch as
       select distinct wk_ch,
              sum(count) as  tot_count_by_wk_ch
         from &lnm1..c_count_weekchall_wordall_scr 
		 group by wk_ch
		 ;
quit;
*=232 ;
*--------------------------------------------------------------------------------------;
*-----Percent that single week makes as a percent of running total through that week --;
*--------------------------------------------------------------------------------------;
proc sort data=&lnm1..c_count_weekchall_wordall_scr (keep=word count wk_ch wk) 
            out=t3;
   by word 
      wk_ch ;
run;
*=3,283,264;
data t4 ;
   set t3 ;
      by word 
         wk_ch ;

 retain sum_count;

 if first.word then sum_count=count;
 else sum_count=sum(count, sum_count);  

 if sum_count=0 then Percent_for_week=0;
 else Percent_for_week=  count/ sum_count * 100 ;
run;
*=3,283,264;
*--------------------------------------------------------------------------------------;
*-----combining all stats --;
*--------------------------------------------------------------------------------------;
data all_stat1;
   merge t2 (in=a)
         t4 (in=b)
		 ;
	  by word 
         wk_ch ;
 if b then do;
   if b and not a then do;
     time_interval= 0 ;
     time_interval_from1st= 0 ;
   end;  
 end;
run;

proc sql noprint ;
   create table all_stat2 as
      select a.* ,
             b.tot_count_by_wk_ch
	     from all_stat1 a, 
              cum_tot_wkch b
		 where  a.wk_ch=b.wk_ch
		 ;
quit;
*=3,283,264;


**********************************************************************
    ALL STATS ARE CREATED USING BASE 
              /occcntrl/Data Analytics/Projects/Text_Analytics/Phase_2/Cluster/
              FACTIVA_MASTER_FILE.sas7bdat
*******************************************************************;

*--------------------------------------------------------------------------------------;
*----- Time elapsed between occurrences of high value words           -----------------;
*--------------------------------------------------------------------------------------;
/*
proc sort data=&lnm2..FACTIVA_MASTER_FILE (where=(word='aa'))
    out=test0;
  by wk_ch
     index_word;
run;  */
proc sort data= &lnm2..FACTIVA_MASTER_FILE (keep=doc_date doc_id word wk_ch index_word index_row)
		  out=t1_M;
   by word
      wk_ch;
run;
*1366812 observations and 6 variables ;
proc freq data=t1_m noprint;
   tables
      word * wk_ch  
	  /list missing out=t2_m (drop=percent);
run;
*from T1_M= 1366812 to T2_M = 205474;

proc sql noprint ;
   create table t3_m as 
      select distinct a.word ,
	         a.wk_ch ,
			 a.count ,
	         b.doc_date
		from t2_m a ,
		     t1_m b
	   where a.word=b.word 
	     and a.wk_ch=b.wk_ch
		 ;
	         
quit;
*=305826 ;
proc sort data=t3_m nodupkey
      out=t3_m_dedup ;
	by word
       wk_ch 
       count  ;
run;
* 205474 ;
 
data t4_m (keep=word wk wk_ch count time_interval time_interval_from1st /*doc_date*/);
   set t3_m_dedup ;
     by word
        wk_ch;

  retain wk_ch_first wk_first;  
  format wk weekv5. ;

  wk=doc_date ;
  wk_prev=lag(wk);
  
  if first.word then do;
     wk_prev=. ;
     cnt_first=1;
     wk_ch_first=wk_ch ;
	 wk_first=wk ;
	 time_interval=0;
	 time_interval_from1st=0;
  end;
  else do;
     cnt_first=0;	 
	 time_interval=wk - wk_prev ;
     time_interval_from1st= wk - wk_first ;
  end;   
run;
 *=205474;
/*--
data t4_m_test (where=(strip(word)='author')
                keep=word wk wk_ch count time_interval time_interval_from1st doc_date);
   set t3_m_dedup ;
     by word
        wk_ch;

  retain wk_ch_first wk_first;  
  format wk weekv5. ;

  wk=doc_date ;
  wk_prev=lag(wk);
  
  if first.word then do;
     wk_prev=. ;
     cnt_first=1;
     wk_ch_first=wk_ch ;
	 wk_first=wk ;
	 time_interval=0;
	 time_interval_from1st=0;
  end;
  else do;
     cnt_first=0;	 
	 time_interval=wk - wk_prev ;
     time_interval_from1st= wk - wk_first ;
  end;   
run;
--*/
*--------------------------------------------------------------------------------------;
*-----Summary of number of occurrences (cumulative total) as of a particular week -----;
*--------------------------------------------------------------------------------------;
proc sql noprint;
   create table cum_counts_by_wkch as
       select distinct wk_ch,
              sum(count) as  tot_count_by_wk_ch
         from t4_m
		 group by wk_ch
		 ;
quit;
*= 121 ;
*--------------------------------------------------------------------------------------;
*-----Percent that single week makes as a percent of running total through that week --;
*--------------------------------------------------------------------------------------; 

data t5 ;
   set t4_m ;
      by word 
         wk_ch ;

 retain sum_count;

 if first.word then sum_count=count;
 else sum_count=sum(count, sum_count);  

 if sum_count=0 then Percent_for_week=0;
 else Percent_for_week=  count/ sum_count * 100 ;
run;
*=205474 ;

*--------------------------------------------------------------------------------------;
*-----combining all stats --;
*--------------------------------------------------------------------------------------;
data all_stat1;
   merge t5  (in=a)
         t4_m  (in=b)
		 ;
	  by word 
         wk_ch ;
 if a and b then output;
run;
*=205474 ;

proc sql noprint ;
   create table all_stat2 as
      select a.* ,
             b.tot_count_by_wk_ch
	     from all_stat1 a, 
              cum_counts_by_wkch b
		 where  a.wk_ch=b.wk_ch
		 ;
quit;
*=205474 ;

*--------------------------------------------------------------------------------------;
*-----merge stats back to master file --;
*--------------------------------------------------------------------------------------;

proc sql noprint ;
   create table &lnm2..FACTIVA_MASTER_FILE1 as
      select a.* ,
	         b.count ,
             b.sum_count ,
			 b.wk ,
             b.time_interval ,
			 b.time_interval_from1st ,
			 b.Percent_for_week ,
			 b.tot_count_by_wk_ch
	     from &lnm2..FACTIVA_MASTER_FILE a, 
              all_stat2 b
		 where  a.word = b.word and a.wk_ch=b.wk_ch
		 ;
quit;





