Les données dont j'ai besoin : 

_Une organisation peut contenir plusieurs sociétés, une société peut contenir plusieurs établissements_

* SOCIETE : class Company()->id, name, industry (secteur d'activité), salesrep (commercial), (class)software.id, buying_group (centrale d'achat)
* ETABLISSEMENT : class Store()-> id, name, coordinate, (class)company.id
* SOFTWARE : id, company (éditeur de logiciel)