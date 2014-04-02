UIKit+PivotalCore adds categories on UIView and UIViewController which aim to make it easier to load nib-based classes from other nibs.

To use this functionality, a few steps are required:

For views which have a nib as well as an implementation (for instance, with outlets or actions bound back to the instance)

1. Lay out your containing view's nib, and place a placeholder view for the class you want to instantiate
2. Edit the view's class to be the class you want to load
3. Ensure the class you want to load has a nib with the same name as the class (e.g. FooClass.{h,m} has a corresponding nib FooClass.xib, FooClass~iphone.xib, or FooClass~ipad.xib)
4. Set it up with autolayout constraints if appropriate
5. Give the view a unique restoration identifier beginning with "placeholder" (e.g. "placeholder-FooClass")

When this nib is loaded, the view will be correctly instantiated with its inner bindings and constraints set up, preserving its outer bindings and constraints.  This aims to make it easier to reuse view classes with nibs as well as implementation files in larger projects.

![Containing Nib](http://i.imgur.com/Bzyc4gH.png)
![Reused View Nib](http://i.imgur.com/CsaUdza.png)
![Reused View Files](http://i.imgur.com/jK3rKaH.png)

![Before](http://i.imgur.com/nbDMq9V.png)
![After](http://i.imgur.com/EDKmJrW.png)