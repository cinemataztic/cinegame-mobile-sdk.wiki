SDK `v1.7.0` adds the LayoutAnimator component, which is a powerful component for animating Unity UI LayoutGroups. The standard Unity UI Layout is powerful, but it lacks the ability to smoothly interpolate positions and dimensions as groups are reordered and elements are added or removed. This component adds that ability.
This can be used to smoothly animate a dynamic highscore list or a bucket of elements that can received drag'n'dropped items etc.
The element tracking is done automatically, but if you want to add or insert an existing element outside the LayoutGroup (eg an item being dragged and dropped), you can invoke the AddElement (append element at bottom of list) or InsertElement (insert on top) method.
When elements are removed or destroyed, you can choose how they are animated-- currently from three options:
* ScaleDown
* FadeOut
* ScaleAndFade (both effects combined)