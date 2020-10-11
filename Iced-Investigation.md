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