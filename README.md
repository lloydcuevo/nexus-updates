# Speech model for NEXUS

These six files together are one ONNX model that writes down speech letter by letter. NEXUS uses it in Auto Cut to hear stutters.

It is a modified version of [Khalsuu/filipino-wav2vec2-l-xls-r-300m-official](https://huggingface.co/Khalsuu/filipino-wav2vec2-l-xls-r-300m-official), Apache License 2.0. Changes: exported to ONNX, weights reduced to 4 bits, and split into parts.
