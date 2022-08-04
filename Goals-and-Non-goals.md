# Goals

1. Provide a performant, robust and type-safe API to interact with Homebrew on macOS — Core commands supported in the initial release with an increasing support for commands in each subsequent release.

2. Maintain portability — Work with several toolchains, avoid external dependencies.

3. Easy to work with — Reasonable defaults, plentiful overrides, intuitive exception handling.

4. Establish a high quality codebase; make effective use of facilities provided by modern C++ standards (11 and above, but focus on 20 and 23).

5. Provide lucid, comprehensive documentation of the API and library internals.

5. Serve as a learning mechanism for the author — Intermediate/advanced C++ techniques, library authorship and maintenance. Further, serve as a learning mechanism for new C++ programmers and the community — Reading library code should be pleasant, helpful "cues" for a variety of techniques used in the source.

&nbsp; 

# Non-goals

1. Provide a comprehensive API to the entirety of Homebrew at all times; Homebrew is enormous, I am a graduate student and work on Barrel in my spare time. API support will be on a best-effort and community recommendation basis.

2. Support Linuxbrew or non-Apple platforms.

&nbsp;

# Undecided (as of now)

1. Provide versioned APIs for different major releases of Homebrew.


