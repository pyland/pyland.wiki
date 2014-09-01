# Purpose

It is highly inefficient to load multiple copies of resources into
graphics memory, as the capacity is limited and the loading operation is
slow. Caching resources allows common shaders and textures to be easily
loaded on demand and unloaded when no longer required, but also permits
reuse - both reducing memory consumption and loading overheads.

The available graphics memory on the Pi is by default 64MB (set at
boot time by configuration files). A major portion of this memory is
already used before the application starts, so graphics memory
conservation is highly important on the Pi.



# Overview of Classes

## CacheableResource

Templated super class. CacheableResources are loaded when they are used
and destroyed when no longer referenced.


## ResourceCache

A templated class for storing CacheableResources. It maps resource names
to CacheableResources within a single OpenGL context.

## Examples of CacheableResources

* Shader
* TextureAtlas



# Implementation

## CacheableResource

Upon a call to new_shared() the resource is loaded by delegating
construction to the sub-class's new_resource() function, which returns a
shared pointer. new_shared() also sets the resource's name.

The get_shared() function will query the current graphics context's
resource cache (constructing it if necessary) for a given resource by name, and will return the
result (the resource may be constructed by the request).

## ResourceCache

A resource may be requested from a cache. If the resource is loaded, it
simply returns a shared pointer to the resource. If the resource is not
loaded, it is loaded and a shared pointer is returned. The cache stores
weak pointers to the loaded resources so that disused resources will be
unloaded.

Resources are constructed by calling the CacheableResource's
new_shared() function.
