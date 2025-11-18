css 18/10

button styling:

----standaard nodig om te beginnen met stylen
appearance:none;
font-size:1em;
font-family:inherit;

&focus-visible{ ------- voor de tab focus
outline: solid .15em currentcolor;
outline-offset: 3em;
}

&active{ ------- voor feedback dat je er op klikt, door te verplaatsen.
translate: 0 1px;
}


input styling:

----standaard nodig om te beginnen met stylen
appearance:none;
font-size:1em;
font-family:inherit;

background-image:url();
background-size:1.5em;
background-repeat:no-repeat;
background-position:.25em center;

padding-inline-start



width:3em;
aspect-ratio:2/1; --------- betekent de verhouding tussen breedte en hoogte. nu krijg je 3em width en 1.5em height.