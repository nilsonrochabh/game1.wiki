
var game = new Phaser.Game(800, 600, Phaser.AUTO, '', { preload: preload, create: create, update: update });


function preload() {

    game.load.image('sky', 'assets/night_sky.jpg');
    game.load.image('lua', 'assets/lua.png');
    game.load.image('galho', 'assets/galho.png');
    game.load.image('galho1', 'assets/galho1.png');
     game.load.image('folha', 'assets/folha.png');
    
}
var button;


function create() {
   
   


    game.add.sprite(0, 0, 'sky');
    game.add.sprite(0, 0, 'lua');
    game.add.sprite(-50, 10, 'galho');
    game.add.sprite(450, 220, 'galho1');
        //folha = game.add.sprite(400,500,'folha');
  



    button = game.add.button(game.world.centerX -200,50, 'folha', actionOnClick, this, 2, 1, 0);
    button.onInputUp.add(up, this);

  function actionOnClick ()   {

   folha = game.add.group();
    folha.enableBody = true;
    folha.physicsBodyType = Phaser.Physics.ARCADE;

    for (var i = 0; i < 10; i++)
    {
        var folha = folha.create(200 + i * 48,50, 'folha');


  
folha.body.collideWorldBounds=false;
        folha.body.gravity.x = game.rnd.integerInRange(-50, 50);
        folha.body.gravity.y = 20 + Math.random() * 100;
        //star.body.bounce.setTo(0.9, 0.9);
    }  
    }

    
}

function update() {

    
}
