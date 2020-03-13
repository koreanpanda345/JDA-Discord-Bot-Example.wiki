# Getting started, and a Basic bot.
So you want to make a bot in java I see. well you came to a good place to learn how to.

## Getting started

I don't think I need to explain how to get the bot token and stuff. if you don't know how to, you can find many tutorials on youtube for that. But we need to know what ide we want to use. For me, I will be using IntelliJ, but you can use anything, such as Visual Studio Code.

## How to make a Basic Bot in Java.

So First thing firs is that we need a project. in IntelliJ you can click on + Create New Project -> Gradle. click the box next to Java, then next. Type in the project name, for me I am going to call it Bamboo, cause why not. (If you want to, click the dropdown of Artifact Coordinates and can Edit stuff there. I will edit the Group Id to be me.koreanpanda.) then click Finish.

## Building Dependencies
So the first thing we need to do is build and import dependencies, especially JDA. in order to do this, we need to use Gradle. 

Locate a file called build.gradle, then open it. next we are going to the dependecies section between the {} we will type in ``compile 'net.dv8tion:JDA:VERSION'`` replace VERSION with the current version, for me as of March 12, 2020, the version is 4.1.1_112. next go to the repositories section and enter ``jcenter()``. neat, it will pop up a message on the bottom right hand corner, asking about auto-import, just click auto-import and it will import everything for us, when it sees something changed.

## Making the Bot

Next we are going to make a basic program to make the bot work. locate the java folder. it will most likely be ``src -> main -> java`` Then create a class called Bot

neat next lets add a constructor. add the following:
```
private Bot() throws LoginException{
  JDA jda = new JDABuilder
            .createDefault("<YOUR_TOKEN>")
            .build();
}
```
neat, next lets add the Main Method.
```
public static void main(String[] args) throws LoginException{
   new Bot();
}
```

Ok, next lets add a new File, called Listener.

in here you are going to add on to the class line, by adding ``extends ListenerAdapter`` this will make the bot listen to events in here. you will see later on
next lets add the following method:
```
@Override
public void onMessageReceived(@Nonnull messageReceivedEvent event){
   if(event.getAuthor().isBot()) return;
   Message message = event.getMessage();
   String content = message.getContentRaw();
   
   if(content.equals("<YOUR_PREFIX>ping"){
    MessageChannel channel = event.getChannel();
    channel.sendMessage("Pong!").queue();
  }
}
```
Replace <YOUR_PREFIX> with your bot's prefix.

there you go, your all done.