# Still Life, in Motion

**OpenGL · 3D modeling · Phong shading · Camera projection**

I started with an overhead photograph of fruit on a wooden table. From that angle, the rim of the basket looked like a circle. As soon as I tilted the camera, I had to answer a question the photograph couldn’t. How deep was the basket?

[Original project ZIP](finalmodule7%202.zip) · [Design reflection](cs330FINAL.docx) · [Browser reconstruction](docs/index.html)

## Original OpenGL renders

<img width="521" height="438" alt="Screenshot 2026-04-26 at 12 55 22 PM" src="https://github.com/user-attachments/assets/7ab85489-2845-49a8-845f-5af4e9a5575b" />
<img width="486" height="367" alt="Screenshot 2026-04-26 at 12 57 19 PM" src="https://github.com/user-attachments/assets/4fb0db46-a9bd-4505-aab4-9d4b2417bcb8" />


## Where I spent the polygons

| Object | Design decision |
| --- | --- |
| Basket | A cylinder gives the body depth. A torus keeps the rim rounded from an oblique angle. |
| Table and burlap | Textured planes carry the wood grain and woven surface with minimal geometry. |
| Fruit | Scaled spheres, color and highlights distinguish the lemon, lime, oranges and smaller dark fruit. |

I used a warm key light and softer supporting lights. The specular highlight was especially useful on the fruit, where the curve of the surface had to come through without detailed texture maps.

## Exploring the scene

In the original application, WASD moves along the horizontal plane, Q and E change height, the mouse controls pitch and yaw, and the wheel changes travel speed. Orthographic projection brings the scene back to the reference composition. Perspective makes it easier to judge the relative depth of the objects.

The [Three.js study](docs/index.html) is a separate reconstruction based on the design reflection. It uses procedural materials, new object placements and an orbit camera. Open the HTML in a WebGL browser with internet access to load Three.js. Drag to orbit, switch to wireframe to inspect the geometry, or move the key light to isolate its effect.

<details><summary>Original coursework reflection</summary>

How do I approach designing software?

I approach software design by breaking complex systems into smaller, manageable components. In this project, I separated the scene into distinct elements such as the table, cloth, basket, and fruits, and then determined how each object could be constructed using simple geometric primitives.

This structured approach helped me stay organized and ensured that each part of the scene could be built, tested, and refined independently.



What new design skills did I develop?

This project helped me develop spatial design and visual composition skills within a 3D environment. I learned how to:

* Translate a 2D reference image into a 3D scene
* Use proportions and positioning to create realism
* Balance visual quality with low-polygon efficiency

I also improved my ability to use lighting and textures strategically instead of relying on complex geometry.



What design process did I follow?

My design process was iterative. I started with a basic layout using simple shapes and gradually refined the scene by:

* Adjusting object placement
* Applying textures
* Enhancing lighting

Each step built on the previous one, allowing me to improve the scene incrementally.



How can this design approach be applied in the future?

This approach can be applied to future projects by:

* Breaking problems into smaller parts
* Building step-by-step instead of all at once
* Continuously refining based on results

This helps reduce complexity and improves overall quality.




</details>
