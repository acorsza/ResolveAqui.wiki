Os Endpoints utilizados nesse projeto são:

- **companyName** - Nome da empresa, por exemplo: Itaú
- **companyID** - ID da empresa no sistema do Reclame Aqui, no caso do Itaú: 2406

* https://iosearch.reclameaqui.com.br
  * /raichu-io-site-search-0.0.1-SNAPSHOT
    * /companies/search/**{companyName}**
    * /saleproducts/company/**{companyID}**/term/all/featured/all/0/5/productStatusCode/desc
    * /query/companyComplains/10/0?company=**{companyID}**&evaluated=bool:true

* https://iosite.reclameaqui.com.br
  
* https://api-premio.reclameaqui.com.br
  * companies/raichuId/**{companyID}**


