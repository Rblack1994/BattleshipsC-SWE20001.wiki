The general documentation for the original battleships program is well structured but offers a limited amount of information with every method having a brief description of what it does and how it works in the program. The parts of the documentation that are lacking across all the C# files is the documentation of the global variables and how they work in the particular file and other files if applicable.
It is also well documented how there is code before and if statement or for loop describing their basic function.
An example of the current code (from DiscoveryController.cs):

`/// <summary>`
    `/// Attack the location that the mouse if over.`
    `/// </summary>`
    `private static void DoAttack()`
    `{`
        `Point2D mouse = default(Point2D);`

        `mouse = SwinGame.MousePosition();`

        `//Calculate the row/col clicked`
        `int row = 0;`
        `int col = 0;`
        `row = Convert.ToInt32(Math.Floor((mouse.Y - FIELD_TOP) / (CELL_HEIGHT + CELL_GAP)));`
        `col = Convert.ToInt32(Math.Floor((mouse.X - FIELD_LEFT) / (CELL_WIDTH + CELL_GAP)));`

        `if (row >= 0 & row < HumanPlayer.EnemyGrid.Height) {`
            `if (col >= 0 & col < HumanPlayer.EnemyGrid.Width) {`
                `Attack(row, col);`
            `}`
        `}`
    `} `

Here you can see that every new method & function has a small description explaining what the  method/function that follows does and how it works.
It's difficult to say what should be added to the documentation of the code given everyone codes with a different style but here is a list of documentation sections that I feel is needed to make the code feel more complete.

•	Having a more detailed initial summary of what a program is supposed to do and how it relates to the program as a whole or to another .cs file. This is useful for tracking where the variables are being sent and when the methods are being 'activated'. An example is EndingGameController.cs as the summary only states:
	The EndingGameController is responsible for managing the inter	actions at the end of a game. 
This is not a very accurate description of what the file does and how it interacts with the program other than stating what is implied in the name of the file. 
An improved description for the summary of the file could be:
"The EndingGameController is responsible for managing the interactions at the end of the game by displaying a win or lose message based on the outcome of the player calculated from the HumanPlayer class"

•	As stated earlier, having descriptions of global variables in files will not only help the original coder remember what the variables are used for but additionally assists anyone else who attempts to read and understand the code.
As seen in DeploymentController.cs: 
`static class DeploymentController`
`{`
    `private const int SHIPS_TOP = 98;`
    `private const int SHIPS_LEFT = 20;`
    `private const int SHIPS_HEIGHT = 90;  //ship length in y direction`
    `private const int SHIPS_WIDTH = 300;  //ship length in x direction`
    `private const int TOP_BUTTONS_TOP = 72;`
    `private const int TOP_BUTTONS_HEIGHT = 46;`
    `private const int PLAY_BUTTON_LEFT = 693;`
    `private const int PLAY_BUTTON_WIDTH = 80;`
    `private const int UP_DOWN_BUTTON_LEFT = 410;`
    `private const int LEFT_RIGHT_BUTTON_LEFT = 350;`
    `private const int RANDOM_BUTTON_LEFT = 547;`
    `private const int RANDOM_BUTTON_WIDTH = 51;`
    `private const int DIR_BUTTONS_WIDTH = 47;`
    `private const int TEXT_OFFSET = 5;`
    `private static Direction _currentDirection = Direction.UpDown; `
`}`

There is no descriptions for what any of these values mean in the constructor of this class. Even a few words, especially for the SHIPS_ variables as the HEIGHT dimension could be interpreted  in multiple directions. I have added an example of what would be expected in the documentation in red.

These changes will be implemented into our current build of the BattleShips program.
