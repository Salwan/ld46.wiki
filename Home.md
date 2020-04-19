# Design

## Ideas

* how about an ability that adds perpendicular extensions from paddles to be able to slap pieces away with the mouse. almost free to implement!

## Game

### Enemy Types

1. "square" aims at core at spawn, continues to aim in that direction, has a timed life so will expire and die if it stayed on screen for too long
2. "triangle" aims at core at spawn and continuously adjust to aim at core, needs to be flicked hard enough for it to leave screen or impact corner or another enemy at sufficient force. Has a timed life too.
3. "circle" aims at core, faster than other enemies, constantly adjusts trajectory to act dodge (using circle random point function), if it impacts another piece fast enough, will split into two triangles! If it impacts the corners hard, it dies. No timed death!

### Bosses:

Have health and no timed death.

1. "tosser" stays at distance R from core and moves in a surrounding circle. Pieces that travel at it from direction of core at sufficient speed damage it, cannon fire also damage it, pieces that collide coming from behind gets tossed towards core at ++ speed, tosser constantly changes position and stays in-place between changes
2. "assault" fires projectiles that damage core at a low rate, uses a waypoint system so moves from one point to another and turns and starts firing.

### Pickable Abilities:

Allow them to reach core, they follow direct line and only collide with paddles/core.

1. "impulse" generate a circular impulse that push all nearby pieces away from core, at beginning can be used once between cooldowns. If taking another impulse can be used 2 then 3 times between cooldowns. Cooldowns may get longer (balancing)
2. "slowmo" slows down movement of everything except paddles. Levels change how long slow downs can happen, and how many between cooldowns.
3. "cannon" fire projectiles towards enemies, projectiles dont collide with corners and do not get deflected (killed on damage), levels of this ability affect rate of fire, how many are fired, and reload time.

### Pickable Powerups

Each powerup is color coded as good or bad, take good and avoid bad.

1. "wider" widens paddles slightly up to a point. bad version narrows paddles slightly down to a point.
2. "multiply" adds one more paddle and rearranges paddles, you can have up to 4 paddles. bad version takes away paddles, the least number of paddles you can have is 2.
3. "health" fixes core so you can last longer, bad version damages core.

### Env Attacks

3 environment attacks are possible:

1. "blast" a laser beam blast, first is aimed at core for a bit with sound indicating it's about to fire, then fires beam. Causes a lot of damage but if it hits paddle produces a powerful impulse reaction that pushes pieces away from paddle.
2. "asteroids" a field of asteroids comes from one side traveling to other, disintegrate when they collide with pieces destroying/damaging said piece, disintegrate when impacting paddles, and damage core. Indication from where they are about to come in-game.
3. "distortion" a gravity distortion that acts like a tornado, attracting and flinging pieces around everywhere. It cannot be attacked and goes away after a time. It doesn't directly target core, just introduces a bunch of chaos.

## Levels

Level description is gonna be a json file following the format:

```json
{ 
"level":
  [
    {"level1_name": {   // will be used as name of level in-game
      "time": 160,     // total seconds for level, what happens if level is over while there is still a boss?
      "enemies": [
        {"id": "square",// type of enemy
        "start": 0,    // when to start spawning
        "end": 120,    // when to end spawning
        "rate": 1.5,   // once per 1.5 seconds OR..
        "total": 80,   // OR.. 80 enemies per time
        }, ..
      ],
      "powerups": [
        // todo
      ],
      "abilities": [
        // todo
      ]
    }},
    {"level2_name": {
      ..
    }},
    ..
  ]
}
```


