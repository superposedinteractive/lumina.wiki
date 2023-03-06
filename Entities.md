In Lumina, the entity system differs significantly from that of Source. Rather than embedding entities within the map file, entities in Lumina are placed within the scene file. This decision was made due to limitations in the TBLoader plugin we chose to use. Specifically, the plugin did not support point entities in the desired manner, and brush entities were not supported at all.

Entities in Lumina are stored in the `/prefabs/ent` directory. Each entity has a billboarded Sprite3D that makes them easy to select and see in the editor. These sprites are not visible to players unless the developer flag is enabled.

Take a look in the sidebar for information about each entity.
