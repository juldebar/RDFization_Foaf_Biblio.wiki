![Schéma générale](http://mdst-macroes.ird.fr/documentation/RDFization_Foaf_Biblio/jimmy.svg)


On peut avoir deux cas:
* soit il n'existe aucun triplet RDF et on va devoir en créer à partir de sources existantes où les données sont stockées dans d'autres formats.
* soit il existe déjà des triplets RDF qui décrivent ressources, agents, éléments du domaine qui sont plus ou moins liés.

Selon les cas, le workflow se divise en plusieurs étapes:
* step 1: elle créée ou enrichit les fichiers RDF nécessaires aux traitements
** agents.csv: annuaire des agents de l'unité fourni en csv qui va être transformé en triplets RDF FOAF (Java XX / Main.java ??) si le fichier ci-dessous n'existe pas au préalable.
** agents.owl: liste des agents à prendre en compte par le code (Java XX) pour faire le lien entre acteurs et ressources
** bibliontology.rdf: export fourni par Zotero des références bibliographiques de l'unité au format "bibliontology", autre fochier d'entrée du code (Java XX)
* step 2: elle va mettre en relation les personnes (agents foaf) avec les publications (référencées dans Zotero)
** Agents_ext.owl: pour chaque agent foaf, ce fichier dresse la liste de ses publications (sur la base du fichier Zotero fournit en entrée),
** mes_agents.rdf:
** Biblio_ext.rdf: pour chaque référence bibliographique ce fichier conserve les propriétés Dublin Core avec les URIs Foaf des auteurs reconnus dans la liste de contacts fournie en entrée,
** Zotero.rdf ??:
* step 3 (Potentiel_keywords.java ??):
** ne_pas_annoter.txt
	 
