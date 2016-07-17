# Contributing

This project is currently a spare-time thing mostly written by [Nicolas Silva](https://github.com/nical). You can find me on the #rust, #rust-gamedev and #rust-fr irc channels at irc.mozilla.org (nick name: nical), or [@nicalsilva](https://twitter.com/nicalsilva) on twitter.

I would be very happy to welcome pull requests and add you to the list of [awesome contributors](https://github.com/nical/lyon/wiki/Contributors).

You can have a look at the [github issues](https://github.com/nical/lyon/issues). Some of them have the [contrib label](https://github.com/nical/lyon/issues?q=is%3Aissue+is%3Aopen+label%3Acontrib) indicating they are approachable for a first contribution (Not to say you should not try to contribute to other issues! The other ones just require more knowledge and work to get through). 

There is also a rough [TODO list in the wiki](https://github.com/nical/lyon/wiki/TODO).

Since the library is at a very early stage, a good way to contribute is also simply to play around with it, provide feedback and file issues when encountering bugs.

If you want to contribute to the tessellator itself or learn about how it works, you should probably read the [tessellator wiki page](https://github.com/nical/lyon/wiki/Tessellator) that contains some explanation about the algorithm. The page is very incomplete at the moment but hopefully more content will be added soon.

To see the tessellator in action, run the example program in the examples/glium_tess/ directory.

# Branches
* The [master](https://github.com/nical/lyon/tree/master) branch contains the latest release.
* Previous releases have their own branch named after their version numbers (for example [branch 0.0.3](https://github.com/nical/lyon/tree/0.0.3))
* Work is merged in the [inbound](https://github.com/nical/lyon/tree/inbound) branch (the development branch) which is what is eventually merged to master for each release.
* Big features are usually implemented in their own branch.

It is usually best to rebase external contributions on top of the inbound branch, since this is what it will be most likely merged into.

A "release" means publishing to crates.io.

# Testing
run `cargo test` in the tessellator/ directory (where most of the work is happening currently). or `./all.sh test` from the root directory.

Most of the interesting tests are towards the bottom of [tessellation/src/path_fill.rs](https://github.com/nical/lyon/blob/inbound/tessellation/src/path_fill.rs). A lot of them try to trigger specific code paths in the tessellator, and many of them are rendering the same path a few thousand times rotated at different angles to improve the likelihood of finding corner cases.

If the tessellator fails on a certain path, the lyon_extra::debugging::find_reduced_test_case function is very useful as it will try to simplify the path until the bug is not reproduced anymore, and print the most reduced test case it could find to stdout. This makes debugging a lot easier.

# License

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the work by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.
