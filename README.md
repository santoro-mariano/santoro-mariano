# Mariano Santoro

I’m a senior software engineer who builds backend systems and developer tools in Rust and .NET.

## Rust projects

After years of working in .NET, I wanted to bring some of my favorite ideas into Rust.

- [Mora](https://github.com/wolfware-labs/mora-lang) is a language inspired by C#. I’m writing its compiler in Rust and using Cranelift to generate machine code. While building Mora, I found and fixed a stack-probing bug in Cranelift’s RISC-V backend. [Wasmtime PR #15467](https://github.com/bytecodealliance/wasmtime/pull/15467)
- [Pavia](https://github.com/wolfware-labs/pavia) grew out of SignalR’s support for calls in both directions over one connection. I’m building the Rust server. The protocol specifies WebTransport over HTTP/3 as its preferred transport, with WebSocket as the fallback.
- [Artic](https://github.com/wolfware-labs/artic) brings WPF’s declarative XAML views to Rust. It compiles views to Rust and renders them with Vello on wgpu.
- [Moonlit](https://github.com/wolfware-labs/moonlit) is the build and release tool I maintain. It runs pipeline steps as sandboxed WebAssembly components in Wasmtime, so I can run the same plugins on my laptop and in CI.
