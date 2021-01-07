# Investigation of a GUI implementation using WGPU

There are a few GUI projects in Rust - I am mainly looking at Iced for the time being, as its main renderer is implemented with wgpu.

## Investigation of Iced

First I want to know how something such as a Button is rendered and how its state is controlled.

### iced_wgpu::Button

An `iced_wgpu::Button` is a type alias of `iced_native::Button` with an `iced_wgpu::Renderer`.

An `iced_native::Button` provides a platform agnostic Button implementation, that requires a `Renderer` passed to it that satisfies the `Button::Renderer` trait requirements. These requirements include implementations of the draw function.

Next is to examine the `Renderer` implementation itself.

### Renderer

`iced_wgpu` is the wgpu based renderer for `iced_native`, it should therefore have an implementation of the `Renderer` trait to be passed to the `iced_wgpu::Button` type alias. 

The `lib.rs` of iced_wgpu exposes a pub `Renderer` type alias = `iced_graphics::Renderer<Backend>`. This means the actual `Renderer` implementation is in `iced_graphics`, and that takes a `Backend` which contains the actual underlying functionality of the `Renderer`.

### iced_graphics::Renderer

Implements a `Renderer` struct, which takes a `Backend` type parameter to construct. The struct implements `iced_native::Renderer`, which defines a need for a layout + overlay fn.

`iced_wgpu::Backend` defines a number of important functions, possibly most importantly the `draw` function. It implements the `iced_graphics::backend` trait in order to satisfy the `iced_native::Renderer` trait requirements. A `Backend` contains a quad, text, and triangle pipeline (each of which has it's own implementation of the wgpu render_pipeline), and a draw function which is labeled as "Draws the provided primitives in the given `TextureView`."

### Next steps in investigation

Investigate how a `TextureView` is used by the `Renderer<Backend>` to draw objects.

## Current flow of drawing a Button

1. `iced_native` defines general button functionality / state, requires a `Renderer` passed to it with correct functionality
2. `iced_wgpu` defines a `Renderer` type alias - an `iced_graphics::Renderer` with an `iced_wgpu::Backend`
3. the `iced_wgpu::Backend` is responsible for the actual drawing of the button. Further investigation required.
4. The Button defines it's own Renderer trait in order to be drawn. The Button Renderer draw trait is as follows:
```rust
    fn draw<Message>(
        &mut self,
        defaults: &Self::Defaults,
        bounds: Rectangle,
        cursor_position: Point,
        is_disabled: bool,
        is_pressed: bool,
        style: &Self::Style,
        content: &Element<'_, Message, Self>,
        content_layout: Layout<'_>,
    ) -> Self::Output;
```
5. This draw function is defined in the graphics/widgets directory:
```rust
impl<B> iced_native::button::Renderer for Renderer<B>
where
    B: Backend,
{
    const DEFAULT_PADDING: u16 = 5;

    type Style = Box<dyn StyleSheet>;

    fn draw<Message>(
        &mut self,
        _defaults: &Defaults,
        bounds: Rectangle,
        cursor_position: Point,
        is_disabled: bool,
        is_pressed: bool,
        style: &Box<dyn StyleSheet>,
        content: &Element<'_, Message, Self>,
        content_layout: Layout<'_>,
    ) -> Self::Output {
        let is_mouse_over = bounds.contains(cursor_position);

        let styling = if is_disabled {
            style.disabled()
        } else if is_mouse_over {
            if is_pressed {
                style.pressed()
            } else {
                style.hovered()
            }
        } else {
            style.active()
        };

        let (content, _) = content.draw(
            self,
            &Defaults {
                text: defaults::Text {
                    color: styling.text_color,
                },
            },
            content_layout,
            cursor_position,
            &bounds,
        );

        (
            if styling.background.is_some() || styling.border_width > 0 {
                let background = Primitive::Quad {
                    bounds,
                    background: styling
                        .background
                        .unwrap_or(Background::Color(Color::TRANSPARENT)),
                    border_radius: styling.border_radius,
                    border_width: styling.border_width,
                    border_color: styling.border_color,
                };

                if styling.shadow_offset == Vector::default() {
                    Primitive::Group {
                        primitives: vec![background, content],
                    }
                } else {
                    // TODO: Implement proper shadow support
                    let shadow = Primitive::Quad {
                        bounds: Rectangle {
                            x: bounds.x + styling.shadow_offset.x,
                            y: bounds.y + styling.shadow_offset.y,
                            ..bounds
                        },
                        background: Background::Color(
                            [0.0, 0.0, 0.0, 0.5].into(),
                        ),
                        border_radius: styling.border_radius,
                        border_width: 0,
                        border_color: Color::TRANSPARENT,
                    };

                    Primitive::Group {
                        primitives: vec![shadow, background, content],
                    }
                }
            } else {
                content
            },
            if is_mouse_over && !is_disabled {
                mouse::Interaction::Pointer
            } else {
                mouse::Interaction::default()
            },
        )
    }
}
```

## Widgets
A Widget trait is defined, taking two type parameters of `Renderer` and `Message`. The `Renderer` trait here defines a component that can take the state of a user interface and produce an output for it's users. This trait is implemented in `renderer.rs`, where `Output` is defined as a tuple `(Primitive, mouse::Interaction`.

The `Primitive` type here is an enum defined in `primitive.rs`, which defines all possible primitive types:
1. None
2. A group of Primitive types
3. Text
4. Quad
5. Image
6. Svg
7. Clip
8. Translate
9. Mesh2D
10. Cached

TODO: Add more here

## User Interface
Iced defines a function that takes a type parameter of an Application, and outputs a `UserInterface` type to be used later in drawing. This type is made of a root `Element`, a `Layer` and some defined bounds; it also provides the interface for outputting `Messages` that the user can use to define events to update on.

```rust
pub struct UserInterface<'a, Message, Renderer> {
    root: Element<'a, Message, Renderer>,
    base: Layer,
    overlay: Option<Layer>,
    bounds: Size,
}
```

A Layer defines a `layout::Node` and a hash - the hash being used to avoid expensive redraws if the cached layout has not changed. A `Node` defines the bounds of an element and it's children (`Vec::<Node>`).

The `UserInterface` instance in `application.rs` is given the logical size of the state - which is created before the main event loop begins.

## Application State

```rust
pub struct State<A: Application> {
    title: String,
    mode: Mode,
    background_color: Color,
    scale_factor: f64,
    viewport: Viewport,
    viewport_version: usize,
    cursor_position: winit::dpi::PhysicalPosition<f64>,
    modifiers: winit::event::ModifiersState,
    application: PhantomData<A>,
}
```

My main area of interest here is currently the Viewport, as it seems to play a vital role in determining the layout and bounds of the UI type:

```rust
pub struct Viewport {
    physical_size: Size<u32>,
    logical_size: Size<f32>,
    scale_factor: f64,
    projection: Transformation,
}
```
A logical pixel is a representation of the proportional sizes of things being rendered, independent of the underlying physical pixels. This enabled smaller and larger images to maintain graphical consistency rather than being scaled up and down just because they are on a screen with more or less pixels.

The `State` `Viewport` field is filled out with information from the window, which in my case will currently be winit.

The state also keeps track of the current cursor position, as the mouse events in winit don't seem to universally pass the location of the mouse when an event is triggered, and thus we must keep track of it ourselves.

## Current TODOs
1. Create generic type that can be returned from `app.render()`, passed into `compositor.draw()` and drawn.
2. Create system for handling mouse events
    1. Create viewport type
    2. Create Message system for Widget type to emit
    3. Pass Message type into the `app.update()` function to allow user to define on-event logic.