# Development Roadmap

#### What does the future hold for this library?

## Planned html element and css attribute support
See [Planned Support](https://github.com/Sub6Resources/flutter_html/wiki/Planned-Support)

## Version 0.11.0
This version will be focused mainly on fixing some of the issues with `img` that have come up due to recent changes.
 - Issues [#96](https://github.com/Sub6Resources/flutter_html/issues/96), [#97](https://github.com/Sub6Resources/flutter_html/issues/97), and [#98](https://github.com/Sub6Resources/flutter_html/issues/98) in particular will be resolved.
 


## Version 1.0.0 (Anticipated Release: End of Summer/Early Fall)
Version 1.0.0 is going to be a big release, but it also introduces 
some major internal changes that require a pretty high version of 
Flutter (`>=1.7.3` to be precise), so this release will be delayed 
until the master channel of Flutter reaches that version or higher. 
There will very likely be some pre-release versions of 1.0.0 published
to pub in the near future, but the pre-1.0.0 versions will continue to
be developed in parallel with 1.0.0 until 1.0.0 is officially released.

Here's what's on the roadmap, or has already been developed, for version 1.0.0 (with the most notable changes bolded):
- Many, many, bugfixes thanks to a fancy new parser that uses `InlineSpan`s rather than `TextSpan`s to render the flow of the html page.
- The old `HtmlParser` will be removed, and the `RichTextParser` will be deprecated. The new parser will be named `HtmlParser` (this is all internal, no action required).
- The `useRichText` parameter will be deprecated and will default to `false`
- **Support for the `customRender` parameter will be added.**
- All the text-wrapping and whitespace issues have been resolved.
- **CSS Styling (both inline style and in the `<style>` tag)**
  - This may be somewhat buggy in the first few versions since we have to parse the CSS 'in house' so to speak, but basic use-cases shouldn't have too many issues.
  - There will also be a new `style` parameter that allows you to explicitly define margins, padding, and styles for particular elements.
- The default text style will implicitly match the app's text theme. (Fixes [#18](https://github.com/Sub6Resources/flutter_html/issues/18))
- The w3c's CSS/HTML specifications are now the official decider for how stuff should be layed out on the page. We will try to follow those specifications as closely as possible.
- **Some key elements will be officially supported**:
  - `video`
  - `audio`
  - `iframe`
  - There will be an issue opened soon so anybody wanting to discuss which plugins are the preferred way to display video and audio content.