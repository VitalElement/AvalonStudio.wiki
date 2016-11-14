At these early stages we are relying on Avalonia nightly builds. 

To get these please follow the instructions found here: https://github.com/AvaloniaUI/Avalonia/wiki/Using-nightly-build-feed

Then you need to add another Package source for Avalonia XamlBehaviors, the url to add is:
https://www.myget.org/F/xamlbehaviors-nightly/api/v2

We now also need the Package Source for DockNC which is our docking engine.
https://www.myget.org/F/mabiavalon-ci/api/v2

Once this has been done you should now be able to build the Avalon studio project.