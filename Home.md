Welcome to the ws-library wiki!

*Index.php*

__arquivo clinte do php responsavel por consumir as informações do web service__
```
<?php  //$ws = new SoapClient("http://batista:53180/Library/LibraryWs?wsdl"); ?>
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>ws-library</title>
  <!-- Latest compiled and minified CSS -->
  <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous">
  <script   src="https://code.jquery.com/jquery-2.2.4.js"   integrity="sha256-iT6Q9iMJYuQiMWNd9lDyBUStIq/8PuOW33aOqmvFpqI="   crossorigin="anonymous"></script>
  <!-- Latest compiled and minified JavaScript -->
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js" integrity="sha384-Tc5IQib027qvyjSMfHjOMaLkfuWVxZxUPnCJA7l2mCWNIpG9mGCD8wGNIcPD7Txa" crossorigin="anonymous"></script>

  <style media="screen">
    body{
      background-color: #774F38;
    }
    nav{
      border-radius: 0px !important;
    }
    .view{

    }
  </style>
</head>
<body>
  <nav class="navbar navbar-default navbar-fixed-top">
    <div class="container-fluid">
      <!-- Brand and toggle get grouped for better mobile display -->
      <div class="navbar-header">
        <button type="button" class="navbar-toggle collapsed" data-toggle="collapse" data-target="#bs-example-navbar-collapse-1" aria-expanded="false">
          <span class="sr-only">Toggle navigation</span>
          <span class="icon-bar"></span>
          <span class="icon-bar"></span>
          <span class="icon-bar"></span>
        </button>
        <a class="navbar-brand" href="#">WS-Library</a>
      </div>

      <!-- Collect the nav links, forms, and other content for toggling -->
      <div class="collapse navbar-collapse" id="bs-example-navbar-collapse-1">
        <!--select for item -->
        <form class="navbar-form navbar-right" method="get" action="index.php">
          <div class="form-group">
            <input type="text" class="form-control" placeholder="Consultar" name="search">
          </div>
          <button type="submit" class="btn btn-default">Ir</button>
        </form>
        <ul class="nav navbar-nav navbar-right">
          <li><a href="#adicionar">Adicionar</a></li>
          <li><a href="#alterar">Alterar</a></li>
          <li><a href="#remover">Remover</a></li>
        </ul>
      </div><!-- /.navbar-collapse -->
    </div><!-- /.container-fluid -->
  </nav>

    <div class="row view" id="cadastrar">
      <div class="col-md-6 col-md-offset-3">
        <div class="well">
          <form class="form-group" action="index.php" method="post">
            <label for="titulo">Titulo</label>
            <input type="text" id="titulo" class="form-control" name="titulo"><br>
            <label for="autor">Autor</label>
            <input type="text" class="form-control" name="autor" id="autor"><br>
            <label for="editora">Editora</label>
            <input type="text" class="form-control" name="editora" id="editora"><br>
            <label for="edicao">Edicao</label>
            <input type="number" class="form-control" name="edicao" id="edicao"><br>
            <label for="isbn">ISBN</label>
            <input type="number" class="form-control" name="isbn" id="isbn"><br>
            <input type="submit" value="Cadastrar" class="form-control" name="cadastrar" ><br>
          </form>

          <?php

          if(!empty($_POST["cadastrar"])){
            $isbn = (float) $_POST['isbn'];
            $edicao = (int) $_POST['edicao'];

            $param = array(
              "titulo"=>$_POST["titulo"],
              "editora"=>$_POST["editora"],
              "isbn"=>$_POST["isbn"],
              "edicao"=>$_POST["edicao"],
              "autor"=>$_POST["autor"]
            );
            $a = $ws ->__soapCall("cadastro", array($param));

            if($a->result != null)
              print "Salvo com sucesso.";
          }

           ?>

        </div>
      </div>
    </div>



<!-- consultando livro -->

<div class="col-md-6 col-md-offset-3 view">
  <div class="well">
    <?php
    ///consultar
    if(!empty($_GET['search'])){
      $a = ($ws ->__soapCall("consultar", array(array("isbn"=> $_GET['search']))) );

      if(@$a->return != null){
        print ($a->return->autor."<br>");
        print ($a->return->titulo."<br>");
        print ($a->return->ISBN."<br>");
        print ($a->return->editora."<br>");
      }else print "ISBN não encontrado";
    }
    ?>
  </div>
</div>


<!-- consultando livro -->


  <div class="row view" id="remover">
    <div class="col-md-6 col-md-offset-3">
      <div class="well">
        <h2>Remover</h2>

        <form action="index.php" method="get" class="form-group">
          <label for="isbn">Informe o ISBN</label>
          <input type="number" name="remover" class="form-control" id="isbn"><br>
          <input type="submit" value="Remover" class="form-control"><br>
        </form>
        <?php
        ///remover
        if(!empty($_GET['remover'])){
          $a = ($ws ->__soapCall("excluir", array(array("isbn"=> $_GET['remover']))) );

          if(@$a->return != null){
            print ($a->return."<br>");
          }else print "ISBN não encontrado";
        }

        ?>
      </div>
    </div>
  </div>


  <div class="row view" id="alterar">
    <div class="col-md-6 col-md-offset-3">
      <div class="well">
        <h2>Alterar</h2>

        <form action="index.php" method="get" class="form-group">
          <label for="isbn">Inform o ISBN</label>
          <input type="number" name="alter_in" class="form-control"><br>
          <input type="submit" value="Alterar" class="form-control"><br>
        </form>

        <?php
        ///consultar
        if(!empty($_GET['alter_in'])){
          $a = ($ws ->__soapCall("consultar", array(array("isbn"=> $_GET['alter_in']))) );

          if(@$a->return != null){?>
            <form method="post" action="index.php" class="form-group">
              Titulo:
              <input type="text" class="form-control" name="titulo" value="<?=$a->return->titulo?>"><br>
              Autor:
              <input type="text" class="form-control" name="autor" value="<?=$a->return->autor?>"><br>
              Editora:
              <input type="text" class="form-control" name="editora" value="<?=$a->return->editora?>"><br>
              Edicao
              <input type="number" class="form-control" name="edicao" value="<?=$a->return->edicao?>"><br>
              ISBN
              <input type="number" class="form-control" name="isbn_alter_out" value="<?=$a->return->ISBN?>"><br>
              <input type="submit" ><br>
            </form>
            <?php }else print "ISBN não encontrado";
          }

          if(!empty($_POST['isbn_alter_out'])){
            $ws ->__soapCall("alterar", array(array("titulo"=>$_POST['titulo'], "editora"=>$_POST['editora'], "isbn"=>$_POST['isbn_alter_out'], "edicao"=>$_POST['edicao'], "autor"=>$_POST['autor'])));
            print "atualizardo com sucesso";
          }
          ?>
      </div>
    </div>
  </div>

<script type="text/javascript">

$(function() {
  $('a[href*="#"]:not([href="#"])').click(function() {
    if (location.pathname.replace(/^\//,'') == this.pathname.replace(/^\//,'') && location.hostname == this.hostname) {
      var target = $(this.hash);
      target = target.length ? target : $('[name=' + this.hash.slice(1) +']');
      if (target.length) {
        $('html, body').animate({
          scrollTop: target.offset().top
        }, 1000);
        return false;
      }
    }
  });

$(window).scroll(function(){
  if($(this).scrollTop() <= 70)
    $("nav").removeClass('navbar-fixed-top');
  else
    $("nav").addClass('navbar-fixed-top');
});

});
</script>

  </body>
  </html>

```

