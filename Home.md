Welcome to the vertxui wiki!

# Fluent HTML

Fluent HTML inside VertxUI is a descriptive replacement for Javascript + HTML. You will need a .css file for your layout too. If really necessary you also need external javascript frameworks, but not something generic like jquery: the javascript that is generated with VertxUI runs everywhere without any browserspecific fixes. It's not 2000 anymore, or so to say "This is not your grandfathers javascript".

## Start

You will start out with Fluent.body or Fluent.header to get access to the body or header of your page. Fluent.document and Fluent.console are at your disposal too for direct browser access.

    Fluent div = Fluent.body.div(null,"Hello world");
    Fluent.console.log("You just pressed F12 to see this message in your console.");

## Children

Fluent is a children based language. It loves children. This is compatible with the descriptive nature: you're just describing your view by creating new children all the time. Don't worry about removing or adjusting graphical things, because that is what ViewOn and ViewOnBoth will do for you automaticly.

You can add children by directly calling methods. The first parameter is practically always a css-class, the second the inner text:

     <div><ul><li class="item">Olah</li></ul></div>

     body.div().ul().li("item","Olah");

If you need more than one child, there are several ways to do so. You can create items with a capital which are not bind yet. With unbinded children you can now created children in a lot of ways, including give a list of children to the constructor of ul(), create a seperate ul-object and add each of them individually, or add a stream.

    <div>
		<ul>
			<li class="item">Olah 1</li>
			<li class="item">Olah 2</li>
			<li class="item">Olah 3</li>
		</ul>
	</div>

	body.div().ul(  Li("item","Olah 1"),  Li("item","Olah 2"),  Li("item","Olah 3")  );
	
	Fluent ul=body.div().ul();
	ul.li("item","Olah 1");
	ul.li("item","Olah 2");
	ul.li("item","Olah 3");

	body.div().ul(  Stream.of("Olah 1","Olah 2","Olah 3").forEach( s->Li("Item",s) ) );
	
## ViewOn and ViewOnBoth

## Callbacks

## Adding external dependencies
