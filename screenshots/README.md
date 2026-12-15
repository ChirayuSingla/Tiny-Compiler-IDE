# Tiny Compiler IDE screenshots

These Windows captures show the compiler running real Tiny programs. The IDE keeps earlier terminal runs visible, so the terminal and current editor can show different revisions.

| Screenshot | What to look for |
| --- | --- |
| [01_tokens.png](01_tokens.png) | Loop program tokens and output. |
| [02_ast.png](02_ast.png) | Expandable AST from that compilation. |
| [03_input_wait.png](03_input_wait.png) | VM code while GCD waits for input. |
| [04_execution.png](04_execution.png) | Execution after entering `84 36`. |
| [05_semantic_error.png](05_semantic_error.png) | Semantic error and partial results. |
| [06_stale_results.png](06_stale_results.png) | Retained results after source edits. |
| [07_program_library.png](07_program_library.png) | Categorized example browser and source metadata. |
| [08_live_pipeline.png](08_live_pipeline.png) | Actual compiler statuses while the VM awaits input. |
| [09_control_flow.png](09_control_flow.png) | Graph generated from real nested-loop IR. |
| [10_execution_trace.png](10_execution_trace.png) | Retained VM history and source-line navigation. |
| [11_complexity.png](11_complexity.png) | Conservative nested-loop estimate and assumptions. |
| [12_smart_editor.png](12_smart_editor.png) | Edited source and retained results marked stale. |
| [13_completion_popup.png](13_completion_popup.png) | Separate genuine capture of the QCompleter popup offering supported while completions. Popups are top-level widgets and are not included by the main window's grab method. |
| [14_realtime_compilation.png](14_realtime_compilation.png) | Generated instructions updated by typing alone; revision 8 compilation is separate from revision 6's retained runtime. |
| [15_terminal_input.png](15_terminal_input.png) | Current cached compilation running and waiting for the first of two terminal inputs. |
| [16_terminal_results.png](16_terminal_results.png) | Actual `sum = 42` after `20` and `22` were entered sequentially in the terminal field. |

Most views were captured with Qt’s `MainWindow.grab()`. The completion popup is captured separately because Qt displays it in its own window.

From the repository root, run `python tools/verify_gui.py` with `QT_QPA_PLATFORM` unset to recapture these views. The [verification record](verification.json) lists the executed checks.
