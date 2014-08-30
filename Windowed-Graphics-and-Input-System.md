# Overview of Classes

## GameWindow

Initialises and manages the graphics system of the game. Also passes
input events through to an owned input manager.

## InputManager

Abstracts SDL input events and provides a callback system.

## GraphicsContext

An abstracted, unique identifier for OpenGL contexts.

# Implementation

## OpenGL Graphics Management

### Desktop

Desktop GL is simple to set up using SDL, and follows the standard
proceedure for SDL2 of creating a window with OpenGL support and then
creating an OpenGL context.

### Raspberry Pi

This uses a completely different system to the desktop.

The Raspberry Pi uses OpenGL ES 2.0, which must have its display
surfaces and contexts set up by EGL and the Raspberry Pi specific video
core code.

Direct rendering with EGL has added complications over normal SDL
handled OpenGL. The surface is rendered directly onto the screen - as
such it has no concept of any running windowing system. This means the
surface is presented in-front of any X server, tty, or conventional
framebuffer. The surface is also created in a specific area of the
screen and remains there until it is destroyed.

To emulate being part of the X window system, the EGL surface is updated
(destroyed and recreated with new positioning and sizing) whenever the
SDL window is moved or resized - this takes care of position and size,
but the EGL surface still remains in-front of the entire X server. In
order to allow the application to be switched to the background with
other (foreground) windows in-front, a pixel buffer surface (often
refered to as a PBuffer) is created and rendered to. This offscreen
render is then copied to the SDL window surface (so that it is rendered
by the X server), and will behave like an ordinary windowed application.

Rendering offscreen and copying a buffer is slow, so direct rendering is
used when the window is in the foreground to improve performance. EGL
requires *both* a surface and context to be active for OpenGL calls to
work correctly, so even if the window is completely hidden (e.g. when
minimised), a PBuffer surface is still used. OpenGL calls must be
permitted to run at any time, even if the game window is to be hidden,
as certain state altering calls (loading textures, shaders, or vbos;
enabling and disabling state; etc...) would otherwise have no effect.
