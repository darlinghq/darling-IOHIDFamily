# darling-IOHIDFamily

## Upstream URL

https://github.com/apple-oss-distributions/IOHIDFamily/tree/IOHIDFamily-2238.120.5

The tree is Apple's `IOHIDFamily` at Apple's newest release, `IOHIDFamily-2238.120.5`
(2026-06-05).  `darling-iokituser` pins it as the submodule `darling/submodules/IOHIDFamily`,
builds the `IOHIDLib` plug-in from it and links its headers into `darling/include/IOKit`.

`IOHIDFamily-1633.140.4` was the revision this tree used to carry.  The largest part of the
update is the HID framework restructure (the headers that used to sit at the top of `HID/` are
now under `HID/Headers`, `HID/PrivateHeaders` and `HID/ProjectHeaders`), followed by
`IOHIDEventSystemPlugIns`, `IOHIDSystem`, `IOHIDLib`, `tools`, `hidd` and the DriverKit pieces.

Darling's own part of the tree:

* `IOHIDFamily/AppleHIDUsageTables.h` — Apple's file in this repository is a 22-line license
  stub, in `IOHIDFamily-2238.120.5` as well, so Darling carries the usage tables imported from
  `IOHIDFamily-1035.70.7`;
* `IOHIDSystem/IOKit/hidsystem/IOHIDDescriptorParser.h` — a `defined(DARLING)` branch that
  includes `<CarbonCore/MacErrors.h>`;
* `IOHIDLib/IOHIDObsoleteDeviceClass.m` — the completion callbacks of the obsolete
  `IOHIDDeviceInterface` report calls;
* `IOHIDFamily/IOHIDEvent{Types,FieldDefs,MacroDefs,StructDefs}.h`: kept from
  `IOHIDFamily-1633.140.4`; Apple stopped publishing them;
* `IOHIDLib/IOHIDDeviceClass.m`: `DARLING` guards around the analytics, set-properties
  forwarding and service registry name code, and around `IOHIDFamilyPrivate.h`;
* `IOHIDLib/IOHIDDeviceClass.m` and `IOHIDTransactionClass.m`: the async report address is a
  `uintptr_t`;
* this README.

The update drops one Darling patch: `IOHIDLib/IOHIDDeviceClass.m` used to send
`kOSNotificationMessageID` messages to `IODispatchCalloutFromMessage()` so that the
completions of asynchronous calls reach the callback in the async reference.  Apple's
`_portCallback` in `IOHIDFamily-2238.120.5` does exactly that, so the local patch is
superseded.

## Updating Source

When updating the source code, make sure to refer to the [`Updating Sources`](https://docs.darlinghq.org/contributing/updating-sources/index.html#updating-sources) section from the Darling Docs website. Additional details (if any) can be found in [`darling/notes/UPDATE_SOURCE.md`](darling/notes/UPDATE_SOURCE.md).
