# One STOW response, three instance outcomes

A batch upload can leave a misleading line in a log: `HTTP 202`. Which instances can the caller mark as stored? In this synthetic STOW-RS response, two instances appear in the Referenced SOP Sequence. One carries a warning. A third appears in the Failed SOP Sequence.

The example runs entirely in memory. It uses the DICOM JSON tags for the referenced and failed sequences (`00081199` and `00081198`), the referenced instance UID (`00081155`), and the warning and failure reasons (`00081196` and `00081197`). The fixture contains only fields the parser reads.

## Run the example

With DICOMForge installed, run the following Python code. The output below was checked against [source revision 5616d91](https://github.com/mustafamm072/DicomForge/blob/5616d9101e8ba2958a1786bdb20935e45513eda6/src/dicomforge/dicomweb.py).

```python
import json

from dicomforge.dicomweb import DicomwebResponse

# Synthetic DICOM JSON sequence items, one per reported instance.
def item(uid, reason_tag=None, reason=None):
    entry = {"00081155": {"vr": "UI", "Value": [uid]}}
    if reason_tag:
        entry[reason_tag] = {"vr": "US", "Value": [reason]}
    return entry

payload = {
    "00081199": {"vr": "SQ", "Value": [
        item("2.25.101"),
        item("2.25.102", "00081196", 0xB000),
    ]},
    "00081198": {"vr": "SQ", "Value": [
        item("2.25.103", "00081197", 0xA700),
    ]},
}
headers = {"Content-Type": "application/dicom+json"}
response = DicomwebResponse(202, headers, json.dumps(payload).encode())
result = response.store_result()
print(f"HTTP {response.status_code} | assessed={result.assessed} | success={result.is_success}")
for instance in result.stored:
    warning = instance.warning_reason
    detail = "stored" if warning is None else f"stored with warning 0x{warning:04X}"
    print(instance.sop_instance_uid, detail)
for instance in result.failed:
    print(instance.sop_instance_uid, f"failed 0x{instance.failure_reason:04X}")

empty = DicomwebResponse(202, headers).store_result()
print(f"empty body | assessed={empty.assessed} | success={empty.is_success}")
```

## Expected output

```text
HTTP 202 | assessed=True | success=False
2.25.101 stored
2.25.102 stored with warning 0xB000
2.25.103 failed 0xA700
empty body | assessed=False | success=False
```

The warning belongs to instance `2.25.102`, which stays in the stored group. Counting that warning as a third group in addition to stored and failed would double-count the instance. The failed entry makes `is_success` false for this response.

The empty-body control also returns false, for a different reason. Check `assessed` first: a missing body supplies no per-instance evidence. When reconciling a real batch, match reported UIDs to the UIDs sent and keep unreported UIDs unresolved. This experiment exercises response parsing only. It sends no images and measures neither server behavior nor persistence.
