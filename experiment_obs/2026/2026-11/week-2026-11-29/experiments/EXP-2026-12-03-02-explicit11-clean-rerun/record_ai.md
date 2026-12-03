# EXP-2026-12-03-02 — AI experiment record

Author: AI agent (Codex). Human companion: [record.md](record.md).

## Authorization and objective

The researcher authorized a fresh rerun of the eleven-class class-only Qwen3-VL experiment after visible ID-prefix leakage was established in experiment 19. The objective is to hold data selection, class balance, model and LoRA recipe fixed while removing the rendered identifier shortcut.

## Required correction

- regenerate every train/dev/test crop from original source imagery and geometry;
- retain cyan target and gray neighbour boxes but render no identifier, text or black banner;
- use one uniform metadata-ID scheme that never enters pixels;
- assert renderer and ID-style independence across labels and splits;
- train from the untouched Qwen3-VL-8B-Instruct base, never the contaminated adapter;
- evaluate source dev and the same 2,872 ten-scene Cartosat GT candidates.

The researcher still permits train/test geographic exposure for a best-number diagnostic. No result is yet claimed.
