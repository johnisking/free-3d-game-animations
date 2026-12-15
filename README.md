# Free 3D Game Animations: 40 Humanoid Motions + 6 Creatures (BVH, GLB, CC0)

40 humanoid motions as BVH and in one GLB, plus animated rigs for a dog, dragon, bird, fish, snake and spider. Public domain (CC0): use them in commercial games, no credit needed.

![Walk](preview-walk.gif) ![Dance](preview-dance.gif)

## Humanoid motions

`bvh/` has one file per motion. `humanoid_all_motions.glb` has a simple mannequin with all 40 as animation clips (clips that loop end in `-loop`).

- Moving: walk, run, jog, sneak, march, strut, tired walk, zombie walk, roll, slide
- Standing: idle, guard (fight stance), crouch idle
- Action: jump, fall, punch, kick, cast spell, throw, block, dodge
- Weapons: slash, combo slash, thrust, spin slash, overhead smash
- Shooting: pistol, rifle, bow
- Climbing: hang from a ledge, shimmy, climb up
- Reactions: hit react, knock down, dizzy
- Social: wave, cheer, bow, pick up, dance

The skeleton has 19 bones named Hips, Spine, Chest, Neck, Head, LeftShoulder, LeftUpperArm, LeftLowerArm, LeftHand, LeftUpperLeg, LeftLowerLeg, LeftFoot and the same on the right. Godot's humanoid bone map and VRM use these names, so retargeting in Godot is a matter of picking the humanoid profile. For a Mixamo or Unreal character, import the BVH into Blender and retarget it there.

Walks and runs play in place. The motions are generated from code, not motion capture: they are clean and loop well, but they are simpler than studio mocap.

## Creatures

`creatures/` has one GLB per creature, each a stand-in mesh with its skeleton and clips:

| File | Clips |
|---|---|
| `dog_all_motions.glb` | idle, walk, run, wag, look, jump |
| `dragon_all_motions.glb` | idle, walk, run, fly, glide, roar, swipe |
| `bird_all_motions.glb` | idle, walk, flap, fly, peck, look |
| `fish_all_motions.glb` | idle, swim, fast, turn, bite |
| `snake_all_motions.glb` | idle, slither, rise, strike, look |
| `spider_all_motions.glb` | idle, walk, run, attack, jump |

These use the same bone names as the creature rigs from the [3D Auto Rigger](https://gameshipkit.com/tools/auto-rig-3d/), so a clip plays on your own dragon or dog rigged there.

Tested: all files import into Godot 4.7 with their skeletons and every clip.

## Change the motions

Everything here was made with [3D Motion Generator](https://gameshipkit.com/tools/motion-generator-3d/), a free browser tool. There you can change stride, arm swing, lean, energy and weight with sliders, mirror a motion, or turn a video of yourself into a motion, then export it.

## Licence

[CC0 1.0](LICENSE). Made by Jaehyun Cho ([GameShipKit](https://gameshipkit.com)).
