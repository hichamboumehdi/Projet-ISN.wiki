<?php session_start() ?>
<html lang="fr">
  <head>
  <link rel="stylesheet" href="styles/styles.css"/>
  <meta name="boumehdi" content="CASEINE" charset="UTF-8">
  <title> Recettes </title>
  </head>
  <h3>Recettes</h3>

  <body>
    <?php include("menu-inc.php");
    include("connectpdo.php");?><br/> <!--connexion à la base de données en pdo.


    <!----------------------------DEBUT DE FORMULAIRE---------------------------->
    <form method="post" action="recettes.php"><!--<label> permet de placé le texte devant un input-->
      <label for="ingredients"><div id="text"><b>Choisissez 3 ingrédients que vous avez</label>
      <select name="ingredients" id="ingredients"><!--selection d'un ingrédients-->
        <?php
        $reponse = $bdd->query('SELECT nom,id_ingredients FROM ingredients');?>
        <option value="0">---</option><!--premiere ligne de la selection "---" de valeur 0-->
        <?php
        while($donnees = $reponse->fetch() ) :/* Tant que $donnees affiche un résultat faire...*/
          ?>
          <option value="<?php echo $donnees['id_ingredients'] ?>" <?php if(!empty($_POST["ingredients"]) &&
          $_POST["ingredients"] === $donnees['id_ingredients']) { echo "selected='selected'"; }?>>
          <?php echo $donnees['nom']; ?></option><!--test pour garder notre selection et affichage des ingredients-->
          <?php 
        endwhile;
        ?>
      <input type="hidden"><!--fermeture du <select>-->

      <select name="ingredients2" id="ingredients2"><!--même manipulationpour l'ingrédient 2-->
        <?php
        $reponse2 = $bdd->query('SELECT nom,id_ingredients FROM ingredients');?>
        <option value="0">---</option>
        <?php
        while($donnees2 = $reponse2->fetch() ) :
          ?>  
          <option value="<?php echo $donnees2['id_ingredients'] ?>" <?php if(!empty($_POST["ingredients2"]) && 
          $_POST["ingredients2"] === $donnees2['id_ingredients']) { echo "selected='selected'"; }?>> 
          <?php echo $donnees2['nom']; ?></option>

          <?php 
        endwhile;?>

      <input type="hidden">
      
      <select name="ingredients3" id="ingredients3"><!--même manipulation pour l'ingrédient3-->

        <?php
        $reponse3 = $bdd->query('SELECT nom,id_ingredients FROM ingredients');?>
        <option value="0">---</option>
        <?php      
        while($donnees3 = $reponse3->fetch() ) :
          ?>
          <option value="<?php echo $donnees3['id_ingredients'] ?>" <?php if(!empty($_POST["ingredients3"]) && 
          $_POST["ingredients3"] === $donnees3['id_ingredients']) { echo "selected='selected'"; }?>> 
          <?php echo $donnees3['nom']; ?></option>

        <?php endwhile;?>
      <input type="hidden"></br>

      <label for="convives">Nombre de convives (facultatif)</label>
      <select name="convives" id="convives"><!--choix d'un nombre de convives-->

        <option value="0"> --- </option><!--toutes les convives sélectionnables-->
        <option value="1">1</option>
        <option value="2">2</option>
        <option value="3">3</option>
        <option value="4">4</option>
        <option value="5">5</option>
        <option value="6">6</option>
        <option value="7">7</option>
        <option value="8">8</option>
        <option value="9">9</option>
        <option value="10">10</option>
        <option value="11">11</option>
        <option value="12">12</option>
        <option value="13">13</option>
        <option value="14">14</option>
        <option value="15">15</option>
        <option value="16">16</option>

      <input type="submit" name="submit" value="Rechercher une recette" /><!--validation de la recherche-->
    </form>	</div></b>
    <!-----------------FIN DE FORMULAIRE---------------------->
    <?php
    if(isset($_POST['submit'])){
      $selected_val= $_POST['ingredients']; /*attribution des variables aux champs*/
      $selected_val2 = $_POST['ingredients2']; 
      $selected_val3 = $_POST['ingredients3']; 
      $convives=$_POST['convives'];

      if($convives!=0){/*si nous n'avons pas choisis un nombre de convive $query prend la valeur..*/
        $query= $bdd->query("SELECT DISTINCT id_recette, nom, recettes, convives FROM combinaison c, recette r WHERE 
        c.id_crecette=r.id_recette 
        AND (id_cingredients='$selected_val' OR id_cingredients='$selected_val2' OR 
        id_cingredients='$selected_val3')");}

      else{/*sinon $query prend la valeur...(de cette manière $query aura toujours une valeur)*/
        $query= $bdd->query("SELECT DISTINCT id_recette, nom, recettes, convives FROM combinaison c, recette r WHERE
        c.id_crecette=r.id_recette AND (id_cingredients='$selected_val' OR id_cingredients='$selected_val2'
        OR id_cingredients='$selected_val3')");
      }

      ?>
      <div id="affrecette"><!--div pour le css-->
        <?php

        while($resultat=$query->fetch() ):/*tant que $resultat sort un résultat*/
          echo '<font color="red">Nom de la recette: </font>'.$resultat['nom'].'</br>';/*afficher le nom de la recette*/

          if ($convives!=0){/*si nous n'avons pas choisis de convives*/
            echo '<font color="red">Pour: </font>'.$convives.'<font color="red"> personnes.</font>'.'</br>';}/*aff nbr de convives*/

          else{/*affichage*/
          echo '<font color="red">Pour: </font>'.$resultat['convives'].'<font color="red"> personnes.</font>'.'</br>';}
          echo '<font color="red">Recette: </font>'.$resultat['recettes'].'</br>';
          echo '<font color="red">Voici les ingrédients dont vous avez besoin:</font></br>';
          $idrec=$resultat['id_recette'];/*$idrec prend la valeur l'id de la recette*/
          $query2=$bdd->query("SELECT * FROM combinaison WHERE id_crecette='$idrec'");
          while($resultat2=$query2->fetch() ):
            $division=$convives/$resultat['convives'];/*division du nombre choisi par le nombre de la bdd*/
            $multiplication=$division*intval($resultat2['quantite']);/*multiplication par la quantite de la bdd*/
            $idingr=$resultat2['id_cingredients'];
            $id_ingr=$bdd->query("SELECT nom FROM ingredients WHERE id_ingredients=$idingr");

            while($resultat3=$id_ingr->fetch() ):
              $test=preg_replace('/\d/','',$resultat2['quantite']);/*on recupere la partie non-numerique de la variable*/

              if($convives!=0){/*si on choisi in nombre de convives on affiche les quantites multiplié*/
                echo($resultat3['nom'].'--->'.number_format($multiplication,2).' '.$test.'</br>'.'</br>');}

              else{/*sinon on affiche directement la bdd*/
                echo $resultat3['nom'].'--->'.number_format(intval($resultat2['quantite']),2).' '.$test.'</br>'.'</br>';}

            endwhile;
          endwhile;
          echo '<br/>'."----------------------------".'</br>';
        endwhile;


      }
?>
    </div>
  </body>
</html>