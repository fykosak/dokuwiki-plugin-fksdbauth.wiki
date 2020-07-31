====== Plugin fksdbauth ======

Autentizační backend pro Dokuwiki, který využívá množinu uživatelů z FKSDB. Určen je pro přihlašování organizátorů do Dokuwiki. Plugin jenom čte -- vytváření a změny uživatelů je třeba provádět v rámci FKSDB.

===== Nastavení =====

V nastavení musí být správné údaje pro přístup k MySQL serveru FKSDB a zvolen správný seminář.

===== Uživatelé a skupiny =====

  * Uživateli jsou všechny v prvním přiblížení osoby z FKSDB, které jsou v aktuálním ročníku semináře organizátoři zvoleného semináře a mají login ve FKSDB.
    * Aktuální ročník je spočítán dle aktuálního času a doba trvání ročníku se bere od 1. září do 31. srpna.
    * Přesněji uživatelé jsou shodní s loginy ve FKSDB, které patří orgům nebo mají roli ''org'' (např. ''fksoper'').
  * Skupiny jsou totožné s (právovými) rolemi ve FKSDB.
  * Přiřazení uživatele do skupiny vyplývá z přiřazených rolí a toho, zda je organizátor.

==== ACL ====

Členství lidí ve skupinách lze použíz v ACL, uvažované skupiny jsou: ''org'', ''webmaster'' a ''superuser''.


===== Pohledy ve FKSDB =====

  * ''v_dokuwiki_user''
  * ''v_dokuwiki_group''
  * ''v_dokuwiki_user_group'' (přiřazení uživatelů do skupiny)







