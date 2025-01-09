# TextureSelect

Exchange Textures on a UI RawImage or a Material (via MaterialProperty component), either through local events or remotely. Holds an array of Texture2Ds which can be selected from based on texture name, or rotated by invoking Next and Previous methods. 

Starting from v1.6.2 you can set the component's Key property to a fully qualified URI instead of a built texture's name, and the component will then attempt to download that URI as a texture and invoke the OnChange event with that Texture.
