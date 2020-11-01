Bootstrap tutorial 



# Layout 

 .container-fluid ব্যবহার করা হয় ওয়েবসাইট এর পেইজ এর ফুল width দেখানর জন্য

<div class="container-fluid">
  
</div>


Bootstrap layout class sequence: 
.container --child--->.row---child-->.column


Bootstrap brake-points: 
* Extra Large
* Large
* Medium
* Small
* Extra Small


Bootstrap Grid Class: 
একটা row এর ভিতরে সর্বচ্চ ১২ col থাকতে পারে 
.row -> .col1  .col2  .col3  .col4  .col5  .col6  .col7  .col8  .col9  .col10 .col11  .col12  

.col (column) er breakpoint :
* col-xl-* (where * -> 1-12)
* col-lg-* (where * -> 1-12)
* col-md-* (where * -> 1-12)
* col-sm-* (where * -> 1-12)


Offset -- use kora hoy akta colum er pore ba age gap rakhar jonno 
offset-(colum & number)

* offset-xl-* (where * -> 1-12)
* offset-lg-* (where * -> 1-12)
* offset-md-* (where * -> 1-12)
* offset-sm-* (where * -> 1-12)


Reordering column: 
* Reordering class - (order-last & order-first) jodi kono colum ke order last likhe dea hoy tahole seta last e show korbe r jdi first lekha hoy tahole se first e show korbe.

* Reordering e jdi 3 er besi colum thake tahole tokhn colum er position use kore amra colum ke age pore likte parbo.
jemon colum 1 ke jodi order-4 dei tahole se 4 number e cole jabe r jdi colum 4 ke order-1 dei tahole se 1 number e cole asbe.


* Margin - sizes(0-5)
  m - margin sob dik theke 
  ml- margin left
  mr- margin right
  mt- margin top
  mb- margin bottom

* Padding - sizes(0-5)
  p - margin sob dik theke 
  pl- margin left
  pr- margin right
  pt- margin top
  pb- margin bottom