# Fluent HTML

Fluent HTML inside VertxUI is a descriptive replacement for Javascript + HTML. You will need a .css file for your layout too. You do not need a generic javascript framework like jquery too: the javascript that is generated with VertxUI runs everywhere without any browserspecific fixes. It's not 2000 anymore, or so to say: "This is not your grandfathers javascript".

## Start

You will start out with Fluent.body or Fluent.header to get access to the body or header of your page. Fluent.document Fluent.window and Fluent.console are for direct browser access.

    Fluent div = Fluent.body.div(null,"Hello world");

    Fluent.console.log("You just pressed F12 to see this message in your console.");

## Children

Fluent is a children based language. It loves children. This is compatible with the descriptive nature: you're just describing your view by creating new children all the time. Don't worry about removing or adjusting graphical things, because that is what ViewOn and ViewOnBoth will do for you automaticly.

You can add children by directly calling methods. The first parameter is practically always a css-class, the second the inner text:

     <div><ul><li class="item">Olah</li></ul></div>

     body.div().ul().li("item","Olah");

If you need more than one child, there are several ways to do so. You can create items with a capital which are not bind yet. With unbinded children you can now created children in a lot of ways, including giving a list of children to the constructor of ul(), create a seperate ul-object and add each of them individually, or add a stream.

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
	
## Attributes and such

A normal fluent has access to these methods to set features:
* .css(Css.*name*,"value") to set css
* .att(Att.*name*,"value") to set attributes (and a few properties)
* .txt("innerText") to set inner text
* .listen(*eventType*,event->{...}) to add listeners

That should be enough. For your convenience, these are added too:
* .tag() .css(Css.*name*) .att(Att.*name*) .txt() and .listen(*eventType*) to get the values
* .dom() to get the underlying dom node, and Fluent.getByElementId("id") when you start with an existing html page.
* .id("set") and .id() for id's - although you will not be needing these at all, because you'll save the fluents.
* .eval("javascript") for direct javascript execution.
* .textNode() for creating a textnode - do not use this, try to avoid children and text together in a node.
* .hide(boolean) for quick showing and hiding.

An example: these are all equal

    Li("YourClass", Span("explain","bladiebla")).css(Css.display,"block");

    Li().class("YourClass").css(Css.display,"block").span("explain").txt("bladiebla");

    Fluent li = Li().class("YourClass").css(Css.display,"block");
    li.span("explain","bladiebla");

## ViewOn and ViewOnBoth

When things change, you need ViewOn (or ViewOnBoth for two things). There are proper examples in the examples package, but here is a teaser:

    ViewOn<Model> view = body.add(models, m -> {
        if (m==null) {
            return null;
        }
        Fluent result=Div();
        result.span("Welcome to your done list");
        result.ul(m.stream().filter(i->i.isDone()).forEach(i->Li("item",i.getName()));
        return result;
   }

You can now change your models list, and call view.sync() if your model has changed. This way of scripting can be seen in the TodoMvc and MvcBootstrap files: the class View has two callback methods called ...sync() which are called by the controller when the model has changed.

## Callbacks




## Adding external dependencies

