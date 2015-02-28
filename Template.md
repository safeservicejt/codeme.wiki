Use same as View class but you can write friendly code in template file.

Example:

Template::make('body');

In body.php template file:

{name="Minh Tien"}

{extends 'head.php'}

<div class="body-container">

<h4>{name}</h4>

Also, you can write php code there. <?php echo 'Template';?>

<hr>

And many features in Codeme!

Example condition if, elseif, else:

{if $count > 5 || isset($name[4])}

<i>Text</i>

{elseif $count < 5}

<b>Text 2</b>

{else}

<u>Text 3</u>

{/if}

</div>

{extends 'footer.php'}

