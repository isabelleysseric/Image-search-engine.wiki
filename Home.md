# [Moteur de recherche d'images](https://github.com/isabelleysseric/Image-search-engine/wiki)
<br/>
<br/>

# Indexation et recherche d'images par contenu
<br/>
<br/>

<p align='center'>
  <a href="https://github.com/isabelleysseric/Image-search-engine">Image-search-engine</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://github.com/isabelleysseric/Image-search-engine/wiki">Image-search-engine</a> (Wiki)<br/>
  <a href="https://github.com/isabelleysseric">isabelleysseric</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://isabelleysseric.com/">isabelleysseric.com</a> (Portfolio)
  &nbsp; • &nbsp;<a href="https://www.linkedin.com/in/isabelle-eysseric/">isabelle-eysseric</a> (LinkedIn) <br/><br/><br/>
</p>
<br/>
<br/>


## Introduction

<p align='justify'>Développement d'un moteur de recherche d'images qui permet d'extraire d'une base de données d'images, les images les plus similaires (similarité visuelle) à une image de référence.</p><br/>

<p align='justify'>Dans ce travail, je développe une technique basée sur les attributs couleur pour caractériser les images. Cette technique consiste à calculer l'histogramme afin d'avoir des informations relatives à la répartition fréquentielle des couleurs de l'image. L’histogramme est calculé pour chacune des images de la base de données. Une fois ces images caractérisées par leurs histogrammes, j'utilise la distance utiliser euclidienne pour mesurer le degré de similarité entre elles.</p><br/>
<br/>
<br/>

<p align='center'>
  <img src="https://github.com/isabelleysseric/Image-search-engine/blob/main/images/search_engine_cible.png" />
</p>
<br/>
<br/>


## Etapes pour l'application

1. Scénario de recherche d'images
2. Représentation d'une image
3. Histogramme pondéré de couleurs
4. Quantification
5. Mesure de similarité entre les images
<br/>
<br/>


## Etapes pour l'utilisateur
1. Sélection d'un répertoir cible à indexer
2. Exécution de l'indexation
3. Sélection d'une image requête
4. Choix du répertoire cible de recherche
5. Exécution de la recherche
6. Affichage des images les plus similaires par ordre
<br/>
<br/>

