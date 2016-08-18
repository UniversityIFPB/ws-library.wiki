Welcome to the ws-library wiki!

*Index.php*

__arquivo clinte do php responsavel por consumir as informações do web service__
```
<html>
<?php  $ws = new SoapClient("http://batista:53180/Library/LibraryWs?wsdl"); ?>
    <head>
        <meta charset="UTF-8">
        <title></title>
    </head>
    <body>
        <form action="index.php" method="post">
            titulo
            <input type="text" name="titulo"><br>
            autor
            <input type="text" name="autor"><br>
            editora
            <input type="text" name="editora"><br>
            edicao
            <input type="number" name="edicao"><br>
            isbn
            <input type="number" name="isbn"><br>
            <input type="submit" name="cadastrar" ><br>
            
        </form>
        
        <hr>
        <h2>Consultar</h2>        
        
         <form action="index.php" method="get">            
             busca< isbn > 
            <input type="number" name="search"><br>
            <input type="submit" ><br>
            
        </form>
        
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
        
         <hr>
        <h2>Remover</h2>        
        
         <form action="index.php" method="get">            
             remover < isbn > 
            <input type="number" name="remover"><br>
            <input type="submit" ><br>
            
        </form>
        <?php
        //print_r($ws->__getFunctions());
        
        if(!empty($_POST["cadastrar"])){
            print "asd";
            $isbn = (float) $_POST['isbn'];
            $edicao = (int) $_POST['edicao'];
            var_dump($isbn);
            var_dump($edicao);
            
            $param = array(
                "titulo"=>$_POST["titulo"], 
                "editora"=>$_POST["editora"], 
                "isbn"=>$_POST["isbn"], 
                "edicao"=>$_POST["edicao"], 
                "autor"=>$_POST["autor"]
            ); 
            $a = $ws ->__soapCall("cadastro", array($param));
            var_dump($a);
        }
        
        
        
        ///remover
        if(!empty($_GET['remover'])){
            $a = ($ws ->__soapCall("excluir", array(array("isbn"=> $_GET['remover']))) );
            
            if(@$a->return != null){
                print ($a->return."<br>");                
            }else print "ISBN não encontrado";            
        }
        
       ?>
        
        
        <hr>
        <h2>Alterar</h2>        
        
         <form action="index.php" method="get">            
             busca alterar < isbn > 
            <input type="number" name="alter_in"><br>
            <input type="submit" ><br>            
        </form>
        
        <?php
        ///consultar
        if(!empty($_GET['alter_in'])){
            $a = ($ws ->__soapCall("consultar", array(array("isbn"=> $_GET['alter_in']))) );
            
            if(@$a->return != null){?>
                <form method="post" action="index.php">
                    Titulo: 
                    <input type="text" name="titulo" value="<?=$a->return->titulo?>"><br>
                    Autor: 
                    <input type="text" name="autor" value="<?=$a->return->autor?>"><br>
                    Editora: 
                    <input type="text" name="editora" value="<?=$a->return->editora?>"><br>
                    Edicao
                    <input type="number" name="edicao" value="<?=$a->return->edicao?>"><br>
                    ISBN
                    <input type="number" name="isbn_alter_out" value="<?=$a->return->ISBN?>"><br>
                    <input type="submit" ><br>
                </form>
           <?php }else print "ISBN não encontrado";            
        }
        
        if(!empty($_POST['isbn_alter_out'])){
            $ws ->__soapCall("alterar", array(array("titulo"=>$_POST['titulo'], "editora"=>$_POST['editora'], "isbn"=>$_POST['isbn_alter_out'], "edicao"=>$_POST['edicao'], "autor"=>$_POST['autor'])));
            print "atualizardo com sucesso";
        }
        ?>
    </body>
</html>
```

