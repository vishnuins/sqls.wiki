Welcome to the sqls wiki!

SELECT * FROM banyansit.alert;

select count(*), ae.event_id from banyansit.alert_event ae join banyansit.alert a
 on ae.event_id = a.event_id group by ae.event_id;
 
 select * from banyansit.alert where event_id = 15;
 
 select count(*) from banyansit.firms; #320
 
 select count(*) from banyansit.firmsaum; #298
 
 select count(*) 
   from banyansit.firms f 
   left join banyansit.firmsaum fa on f.id = fa.firmid;
   
    select count(*)
   from banyansit.firms f 
   left join banyansit.firmscrm fc on  f.id = fc.firmid
   left join banyansit.firmsecregistered fsg on f.id = fsg.firmid
   left join banyansit.firmshearaboutinstream fhai on f.id = fhai.firmid;
   #order by 1,2;

 select f.id, firmname,crmcustom, (select name from banyansit.firmscrmlookup fcl where id = fc.crmtype) crm_name,
		(select name from banyansit.firmseclookup where id = fsg.firmsecid) firm_security,
        (select name from banyansit.firmshearaboutlookup where id = fhai.hearaboutid) firm_hear
   from banyansit.firms f 
   left join banyansit.firmscrm fc on  f.id = fc.firmid
   left join banyansit.firmsecregistered fsg on f.id = fsg.firmid
   left join banyansit.firmshearaboutinstream fhai on f.id = fhai.firmid
   order by 1,2,3,4,5,6 ;
   
   select count(distinct firmid) from banyansit.firmaddresses order by firmid;
   

