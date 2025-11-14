/*Sample Distribution Analyses*/

libname d "/home/u63582559/BMC Practicum/Year 3 Data Analysis";
proc print data=d.year3_discards_mingshan_031925;
run;

proc format;
value race
1="Hispanic"
2="Black NH"
3="Asian/Pacific Islander NH"
4="Other Pacific Islander/Native Hawaiian"
5="White NH"
6="Other Race NH"
7="Unknown / No Answer NH";

value agecat
0="<12 months"
1="12-23 months"
2="24+ months";
run;

proc freq
data=d.Year3_Discards_Mingshan_031925;
tables AGE_CAT /norow nocol nopercent missing;
format Final_RaceEth race. AGE_CAT agecat.; run;

proc freq
data=d.Year3_Discards_Mingshan_031925;
tables GENDER /norow nocol nopercent missing;
format Final_RaceEth race. AGE_CAT agecat.; run;

proc freq
data=d.Year3_Discards_Mingshan_031925;
tables AGE_CAT*Final_RaceEth /norow nocol nopercent missing;
format Final_RaceEth race. AGE_CAT agecat.; run;

%macro symptom_totals(var);
proc freq
data=d.Year3_Discards_Mingshan_031925;
tables &var. /NOROW NOCOL NOPERCENT;
WHERE &var.>0;
run;
%mend;

%symptom_totals(URTI_TOTAL);
%symptom_totals(Fever_TOTAL);
%symptom_totals(VOMIT_DIARRHEA_TOTAL);
%symptom_totals(ASTHMA_WHEEZE_TOTAL);
%symptom_totals(SINUSITIS_AOM_TOTAL);
%symptom_totals(SOM_TOTAL);
%symptom_totals(RESP_DISTRESS_TOTAL);
%symptom_totals(PHAYRNGITIS_TOTAL);
%symptom_totals(CROUP_TOTAL);
%symptom_totals(BRONCHIOLITIS_TOTAL);
%symptom_totals(ALLERGIC_RHINITIS_TOTAL);
%symptom_totals(DERMITIS_SI_TOTAL);
%symptom_totals(PNEUMONIA_TOTAL);
%symptom_totals(UTI_TOTAL);



/*Sample Univariate Analyses*/

libname d "/home/u63582559/BMC Practicum/Year 3 Data Analysis";
proc print data=d.year3_discards_mingshan_031925;
run;

data d.year3_discards_mingshan_031925;
	set d.year3_discards_mingshan_031925;
	if Final_RaceEth=. then Hispanic_1=.;
	else if Final_RaceEth=1 then Hispanic_1=1;
	else if Final_RaceEth in (2,3,5,6) then Hispanic_1=0;
run;

data d.year3_discards_mingshan_031925;
	set d.year3_discards_mingshan_031925;
	if Final_RaceEth=. then Black_NH_1=.;
	else if Final_RaceEth=2 then Black_NH_1=1;
	else if Final_RaceEth in (1,3,5,6) then Black_NH_1=0;
run;

data d.year3_discards_mingshan_031925;
	set d.year3_discards_mingshan_031925;
	if Final_RaceEth=. then API_NH_1=.;
	else if Final_RaceEth=3 then API_NH_1=1;
	else if Final_RaceEth in (1,2,5,6) then API_NH_1=0;
run;

data d.year3_discards_mingshan_031925;
	set d.year3_discards_mingshan_031925;
	Total_diagnosis=
	SUM(URTI_TOTAL, 
	Fever_TOTAL, 
	VOMIT_DIARRHEA_TOTAL,
	ASTHMA_WHEEZE_TOTAL,
	SINUSITIS_AOM_TOTAL, 
	SOM_TOTAL,
	RESP_DISTRESS_TOTAL, 
	PHAYRNGITIS_TOTAL, 
	CROUP_TOTAL, 
	BRONCHIOLITIS_TOTAL, 
	ALLERGIC_RHINITIS_TOTAL, 
	DERMITIS_SI_TOTAL, 
	PNEUMONIA_TOTAL, 
	UTI_TOTAL
	)proc freq data=d.year3_discards_mingshan_031925;
	tables GENDER*Sp_YN / norow nocol nopercent missing;
run;

proc freq data=d.year3_discards_mingshan_031925;
	tables GENDER*Sp_YN / norow nocol nopercent chisq fisher expected;
run;

proc freq data=d.year3_discards_mingshan_031925;
	tables Final_RaceEth*Sp_YN / norow nocol nopercent missing;
run;

proc freq data=d.year3_discards_mingshan_031925;
	tables Final_RaceEth*Sp_YN / norow nocol nopercent chisq fisher expected;
run;

proc freq data=d.year3_discards_mingshan_031925;
	tables ADENOVIRUS_TOTAL*Sp_YN / norow nocol nopercent missing;
run;

proc freq data=d.year3_discards_mingshan_031925;
	tables ADENOVIRUS_TOTAL*Sp_YN / norow nocol nopercent chisq fisher expected;
run;

proc freq data=d.year3_discards_mingshan_031925;
	tables CORONAVIRUS_NO_COV19_TOTAL*Sp_YN / norow nocol nopercent missing;
run;

proc freq data=d.year3_discards_mingshan_031925;
	tables CORONAVIRUS_NO_COV19_TOTAL*Sp_YN / norow nocol nopercent chisq fisher expected;
run;

proc freq data=d.year3_discards_mingshan_031925;
	tables COVID_19_TOTAL*Sp_YN / norow nocol nopercent missing;
run;

proc freq data=d.year3_discards_mingshan_031925;
	tables COVID_19_TOTAL*Sp_YN / norow nocol nopercent chisq fisher expected;
run;

proc freq data=d.year3_discards_mingshan_031925;
	tables INFLUENZA_TOTAL*Sp_YN / norow nocol nopercent missing;
run;

proc freq data=d.year3_discards_mingshan_031925;
	tables INFLUENZA_TOTAL*Sp_YN / norow nocol nopercent chisq fisher expected;
run;



/*Bivariate Analyses*/

libname d "/home/u63582559/BMC Practicum/Year 3 Data Analysis";
proc print data=d.year3_discards_mingshan_031925;
run;

proc logistic data=d.year3_discards_mingshan_031925 descending;
	class RSV_TOTAL_1 (param=ref ref="0") URTI_TOTAL (param=ref ref="0");
	model Sp_YN=RSV_TOTAL_1 URTI_TOTAL;
run;

proc logistic data=d.year3_discards_mingshan_031925 descending;
	class RSV_TOTAL_1 (param=ref ref="0") URTI_TOTAL (param=ref ref="0");
	model Sp_YN=RSV_TOTAL_1 URTI_TOTAL;
	contrast 'RSV and URTI present' RSV_Total_1 1 URTI_Total 1 /estimate=exp;
run;

proc logistic data=d.year3_discards_mingshan_031925 descending;
	class RSV_TOTAL (param=ref ref="0") PCV20_Protection (param=ref ref="0");
	model Sp_YN=RSV_TOTAL PCV20_Protection;
run;

proc logistic data=d.year3_discards_mingshan_031925 descending;
	class RSV_TOTAL_1 (param=ref ref="0") PCV20_Protection (param=ref ref="0");
	model Sp_YN=RSV_TOTAL_1 PCV20_Protection;
	contrast 'PCV20_protection and RSV_Total both present' RSV_Total_1 1 PCV20_protection 1/estimate=exp;
run;

proc logistic data=d.year3_discards_mingshan_031925 descending;
	class URTI_TOTAL (param=ref ref="0") PCV20_Protection (param=ref ref="0");
	model Sp_YN=URTI_TOTAL PCV20_Protection;
run;

proc logistic data=d.year3_discards_mingshan_031925 descending;
	class URTI_TOTAL (param=ref ref="0") PCV20_Protection (param=ref ref="0");
	model Sp_YN=URTI_TOTAL PCV20_Protection;
	contrast 'PCV20 and URTI Total both present' URTI_TOTAL 1 PCV20_protection 1/estimate=exp;
run;



/*Confounding Analyses*/

libname d "/home/u63582559/BMC Practicum/Year 3 Data Analysis";
proc print data=d.year3_discards_mingshan_031925;
run;

/*Confounding Analyses_Useful in this case*/

proc freq data=d.year3_discards_mingshan_031925;
	tables RSV_Total*URTI_Total / norow nocol nopercent missing;
run;

proc freq data=d.year3_discards_mingshan_031925;
	tables RSV_Total*URTI_Total / norow nocol nopercent chisq fisher expected;
run;

proc freq data=d.year3_discards_mingshan_031925;
	tables RSV_Total_1*URTI_Total / norow nocol nopercent missing;
run;

proc freq data=d.year3_discards_mingshan_031925;
	tables RSV_Total_1*URTI_Total / norow nocol nopercent chisq fisher expected;
run;

proc freq data=d.year3_discards_mingshan_031925;
	tables PCV20_Protection*RSV_Total / norow nocol nopercent missing;
run;

proc freq data=d.year3_discards_mingshan_031925;
	tables PCV20_Protection*RSV_Total / norow nocol nopercent chisq fisher expected;
run;

proc freq data=d.year3_discards_mingshan_031925;
	tables PCV20_Protection*RSV_Total_1 / norow nocol nopercent missing;
run;

proc freq data=d.year3_discards_mingshan_031925;
	tables PCV20_Protection*RSV_Total_1 / norow nocol nopercent chisq fisher expected;
run;

proc freq data=d.year3_discards_mingshan_031925;
	tables PCV20_Protection*URTI_Total / norow nocol nopercent missing;
run;

proc freq data=d.year3_discards_mingshan_031925;
	tables PCV20_Protection*URTI_Total / norow nocol nopercent chisq fisher expected;
run;

proc logistic data=d.year3_discards_mingshan_031925 descending;
	class RSV_Total (param=ref ref="0") URTI_Total (param=ref ref="0");
	model URTI_Total=RSV_Total;
run;

proc logistic data=d.year3_discards_mingshan_031925 descending;
	class RSV_Total (param=ref ref="0") URTI_Total (param=ref ref="0");
	model URTI_Total=RSV_Total_1;
run;

proc logistic data=d.year3_discards_mingshan_031925 descending;
	class PCV20_Protection (param=ref ref="0") RSV_Total (param=ref ref="0") ;
	model RSV_Total=PCV20_Protection;
run;

proc logistic data=d.year3_discards_mingshan_031925 descending;
	class PCV20_Protection (param=ref ref="0") RSV_Total (param=ref ref="0") ;
	model RSV_Total_1=PCV20_Protection;
run;

proc logistic data=d.year3_discards_mingshan_031925 descending;
	class PCV20_Protection (param=ref ref="0") URTI_Total (param=ref ref="0");
	model URTI_Total=PCV20_Protection;
run;


/*Trivariate Analyses*/

libname d "/home/u63582559/BMC Practicum/Year 3 Data Analysis";
proc print data=d.year3_discards_mingshan_031925;
run;

proc logistic data=d.year3_discards_mingshan_031925 descending;
	class RSV_Total_1 (param=ref ref="0") URTI_TOTAL (param=ref ref="0") PCV20_Protection (param=ref ref="0");
	model Sp_YN=RSV_Total_1 URTI_TOTAL PCV20_Protection;
	contrast 'RSV present, URTI present, PCV20 present' RSV_Total_1 1 URTI_TOTAL 1 PCV20_Protection 1 /estimate=exp;
	contrast 'RSV present, URTI no, PCV20 no' RSV_Total_1 1 URTI_TOTAL 0 PCV20_Protection 0 /estimate=exp;
	contrast 'RSV no, URTI present, PCV20 no' RSV_Total_1 0 URTI_TOTAL 1 PCV20_Protection 0 /estimate=exp;
	contrast 'RSV no, URTI no, PCV20 present' RSV_Total_1 0 URTI_TOTAL 0 PCV20_Protection 1 /estimate=exp;
	contrast 'RSV present, URTI present, PCV20 no' RSV_Total_1 1 URTI_TOTAL 1 PCV20_Protection 0 /estimate=exp;
	contrast 'RSV no, URTI present, PCV20 present' RSV_Total_1 0 URTI_TOTAL 1 PCV20_Protection 1 /estimate=exp;
	contrast 'RSV present, URTI no, PCV20 present' RSV_Total_1 1 URTI_TOTAL 0 PCV20_Protection 1 /estimate=exp;
run;

proc logistic data=d.year3_discards_mingshan_031925 descending;
	class RSV_Total_1 (param=ref ref="0") URTI_TOTAL (param=ref ref="0");
	model Sp_YN=RSV_Total_1 URTI_TOTAL RSV_Total_1*URTI_Total;
	contrast 'RSV present, URTI present, interaction' RSV_Total_1 1 URTI_TOTAL 1 RSV_Total_1*URTI_Total 1/estimate=exp;
	contrast 'RSV present, URTI no, interaction' RSV_Total_1 1 URTI_TOTAL 0 RSV_Total_1*URTI_Total 0/estimate=exp;
	contrast 'RSV no, URTI present, interaction' RSV_Total_1 0 URTI_TOTAL 1 RSV_Total_1*URTI_Total 0/estimate=exp;
run;

proc logistic data=d.year3_discards_mingshan_031925 descending;
	class RSV_Total_1 (param=ref ref="0") URTI_TOTAL (param=ref ref="0") PCV20_Protection (param=ref ref="0");
	model Sp_YN=RSV_Total_1 URTI_TOTAL PCV20_Protection;
	contrast 'RSV present, URTI present, PCV20 present' RSV_Total_1 1 URTI_TOTAL 1 PCV20_Protection 1 /estimate=exp;
	contrast 'RSV present, URTI present, PCV20 no' RSV_Total_1 1 URTI_TOTAL 1 PCV20_Protection 0 /estimate=exp;
run;

proc logistic data=d.year3_discards_mingshan_031925 descending;
	class RSV_TOTAL_1 (param=ref ref="0") URTI_TOTAL (param=ref ref="0");
	model Sp_YN=RSV_TOTAL_1 URTI_TOTAL;
	contrast 'RSV and URTI present' RSV_Total_1 1 URTI_Total 1 /estimate=exp;
run;
