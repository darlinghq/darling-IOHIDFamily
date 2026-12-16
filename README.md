# darling-IOHIDFamily

## Upstream URL

https://github.com/apple-oss-distributions/IOHIDFamily/tree/IOHIDFamily-2238.120.5

The tree is Apple's `IOHIDFamily` at Apple's newest release, `IOHIDFamily-2238.120.5`
(2026-06-05).  `darling-IOHIDFamily` is not a submodule of `darlinghq/darling`, so no
superproject pin points at it; Darling's user-space HID library lives in `darling-iokituser`
(`IOKitUser/hidsystem.subproj/`).

`IOHIDFamily-1633.140.4` was the revision this tree used to carry;
`IOHIDFamily-1633.140.4` -> `IOHIDFamily-2238.120.5` is eleven Apple releases (256 files,
+54 416/-22 640).  The largest part is the HID framework restructure — the headers that used
to sit at the top of `HID/` are now under `HID/Headers`, `HID/PrivateHeaders` and
`HID/ProjectHeaders` — followed by `IOHIDEventSystemPlugIns`, `IOHIDSystem`, `IOHIDLib`,
`tools`, `hidd` and the DriverKit pieces.  Apple also deleted its own copies of
`IOHIDEventTypes.h`, `IOHIDEventStructDefs.h` and `IOHIDEventMacroDefs.h`: the new sources
take them from `<IOKit/hid/...>`, which in Darling are the copies in `darling-iokituser`
(`darling/include/IOKit/hid/`).

Darling's own part of the tree:

* `IOHIDFamily/AppleHIDUsageTables.h` — Apple's file in this repository is a 22-line license
  stub, in `IOHIDFamily-2238.120.5` as well, so Darling carries the usage tables imported from
  `IOHIDFamily-1035.70.7`;
* `IOHIDSystem/IOKit/hidsystem/IOHIDDescriptorParser.h` — a `defined(DARLING)` branch that
  includes `<CarbonCore/MacErrors.h>`;
* `IOHIDLib/IOHIDObsoleteDeviceClass.m` — the completion callbacks of the obsolete
  `IOHIDDeviceInterface` report calls;
* this README.

The update drops one Darling patch: `IOHIDLib/IOHIDDeviceClass.m` used to send
`kOSNotificationMessageID` messages to `IODispatchCalloutFromMessage()` so that the
completions of asynchronous calls reach the callback in the async reference.  Apple's
`_portCallback` in `IOHIDFamily-2238.120.5` does exactly that, so the local patch is
superseded and the file is now Apple's, unmodified.

## Updating Source

When updating the source code, make sure to refer to the [`Updating Sources`](https://docs.darlinghq.org/contributing/updating-sources/index.html#updating-sources) section from the Darling Docs website. Additional details (if any) can be found in [`darling/notes/UPDATE_SOURCE.md`](darling/notes/UPDATE_SOURCE.md).
