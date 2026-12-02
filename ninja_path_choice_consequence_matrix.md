# Ninja Path --- Choice & Consequence Matrix

  ---------------------------------------------------------------------------------------
  Player choice  Immediate      Game state change      Gameplay           Narrative
                 outcome                               consequence        consequence
  -------------- -------------- ---------------------- ------------------ ---------------
  **Tell the     The Guardian   No state change is     The Ninja returns  The player
  Guardian the   exposes the    shown; the cheese is   to the Courtyard   experiences the
  truth** about  Ninja and      not consumed.          and can continue   risk of being
  the mission    throws them                           the quest.         honest with an
                 out of the                                               enemy.
                 Castle.                                                  

  **Give cheese  The Guardian   `$hasCheese = false`   The Rat and Pencil The Guardian's
  to the         reveals the                           routes become      love of cheese
  Guardian**     location of                           unavailable; the   becomes an
                 the Treasure                          player can access  unexpected way
                 Room and lets                         the Secret Room.   to gain access.
                 the Ninja                                                
                 enter.                                                   

  **Open the     The Ninja      `$platesFound += 1`    The player gains   A successful
  chest**        finds an                              one of the Plates  infiltration
                 additional                            needed to defeat   produces a
                 Plate of                              the Emperor; the   tangible
                 Knowledge.                            Plate carries      contribution to
                                                       over.              the larger
                                                                          mission.

  **Leave the    The Ninja      No Plate is added.     The player         The player
  Secret Room    finishes this                         permanently loses  sacrifices a
  without        part of the                           access to the      potential
  opening the    quest without                         chest after        reward by
  chest**        taking the                            leaving the room.  choosing not to
                 Plate.                                                   investigate.

  **Feed the     The Rat        `$ratFed = true`;      When the Ninja     A seemingly
  Rat**          accepts the    `$hasCheese = false`   encounters a       small act of
                 cheese and                            Guardian tile, the kindness
                 becomes an                            Rat distracts the  creates an
                 ally.                                 enemy and allows   unexpected
                                                       the Ninja to sneak alliance.
                                                       past. The effect   
                                                       lasts until the    
                                                       next level.        

  **Eat the      The Ninja      `$hasPencil = true`;   The Guardian and   The player
  cheese and     finds the      `$hasCheese = false`   Rat                discovers a
  follow the     message about                         cheese-dependent   mysterious
  pencil         the Secret                            routes become      message
  message**      Chapel and                            unavailable; the   apparently
                 discovers a                           Chapel route       intended for
                 pencil.                               becomes possible.  them.

  **Agree to     The Ninja      `$prayer = true`       The Chapel becomes The player
  pray**         accepts the                           accessible from    chooses to
                 message and is                        the Courtyard.     follow the
                 directed to                                              mysterious
                 find the                                                 instructions.
                 Chapel.                                                  

  **Refuse to    The Ninja      `$prayer = false`      The Chapel route   The player
  pray**         rejects the                           becomes            chooses their
                 religious                             unavailable; the   own wishes over
                 aspect of the                         player can still   the message's
                 quest.                                interact with the  instructions.
                                                       wall and choose    
                                                       what to draw.      

  **Pray in the  The Ninja      `$prayed = true`;      The player gains   The message is
  Secret         receives a     `$actionPoints += 1`   one additional     revealed to be
  Chapel**       blessing and                          Action Point; the  part of a
                 feels                                 blessing can only  temporal loop:
                 compelled to                          be received once.  the Ninja
                 write the                                                creates the
                 original                                                 clue that led
                 message on the                                           them there.
                 wall.                                                    

  **Try to pray  Nothing        No additional reward;  The player cannot  Reinforces the
  again**        happens; the   `$actionPoints`        gain another       one-time nature
                 Chapel         remains unchanged.     Action Point from  of the
                 confirms that                         the Chapel.        blessing.
                 its blessing                                             
                 has already                                              
                 been granted.                                            
  ---------------------------------------------------------------------------------------

## Core design pattern

The player starts with one piece of cheese, which can be used to unlock
one of three mutually exclusive paths:

-   **Guardian path --- progression reward:** an additional Plate of
    Knowledge.
-   **Rat path --- tactical reward:** the Rat distracts a Guardian,
    allowing the Ninja to avoid a fight.
-   **Secret Chapel path --- utility reward:** an additional Action
    Point.

Once the cheese is used, the other cheese-dependent paths become
unavailable. The three choices therefore offer different types of
gameplay advantage, rather than three variations of the same reward.

## Source notes

Based on the implemented passages in the Ninja Path prototype:
`Give cheese to Guard`, `Say truth`, `Secret Room`, `Chest`,
`Give cheese to the rat`, `Rat fed`, `Pencil has been found`, `Prayer`,
`NotPrayer`, `Pray`, `Chapel tile`, and `Pray failed`.

This matrix documents the choices and consequences represented in the
current prototype. It does not assume additional outcomes beyond those
implemented in the passages.
