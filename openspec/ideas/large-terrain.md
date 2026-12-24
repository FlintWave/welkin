# Idea: large streamed terrain

Not started. Raised by the owner on 2026-12-23.

Support landscapes much larger than a 256 m region, stored in chunks that load as people approach, in the manner of the MTerrain plugin for Godot.

## What we know

- MTerrain is MIT licensed, uses an octree for level of detail, and states terrain sizes up to 16 km by 16 km. Its README does not describe the storage or streaming format; its wiki would have to be read. <https://github.com/mohsenph69/Godot-MTerrain-plugin>
- OpenSimulator's own answer is the variable-size region (var-region), which Welkin needs for parity: recovery 6.6.
- Existing viewers receive terrain as a height grid per region. They cannot use another format, so a new one needs either a viewer that supports it or a server that turns chunks into ordinary region terrain.

## Questions to answer first

1. Must it work in today's viewers, or may it need viewer changes?
2. How do parcels, permissions and physics work on land that is not one region?
3. Is it one very large region, or many ordinary regions that share one terrain store?

## Keep possible meanwhile

In 6.6, do not write 256 into terrain, physics or storage code. Read terrain through an interface that takes an area, not a whole region.
