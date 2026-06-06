# SUBMISSION MAPPING - VMAF EVALUATION PIPELINE
**Student:** Tran Diep Linh - 202414634
**Major:** Digital Communication and Multimedia Engineering (ET-E16)

This document provides a quick overview of the submitted files and how they directly map to the 9 requirements of the Submission Checklist. To optimize space and ensure reproducibility, several checklist items have been intelligently integrated into the provided files.

### FOLDER CONTENTS
1. `final_report.pdf`
2. `Run_VMAF_Project.ipynb`
3. `demo.mp4`
4. `Slide.pptx`

---

### MAPPING TO SUBMISSION CHECKLIST

**1. Project Report (Required)**
-> Found in: `final_report.pdf`
- Contains all required sections (Problem Statement, Background, System Design, Architecture diagram, Methodology, Implementation, Evaluation, Limitations, and Future Work).

**2. Code Submission & 8. Reproducibility (Required)**
-> Found in: `Run_VMAF_Project.ipynb`
- The code is fully modular and documented. 
- **Reproducibility:** Instead of submitting separate raw `.py` scripts and a `requirements.txt` that may cause local environment errors, the entire pipeline is packaged into a single Google Colab Notebook (`.ipynb`). Setup instructions, execution commands, and environment setups are explicitly written in the top Markdown cells of this file.

**3. Dataset / Test Inputs (Required)**
-> Found in: `Run_VMAF_Project.ipynb`
- To save upload space and ensure standardized testing, the raw reference video files (Akiyo, Foreman, Mobile) are NOT manually attached. Instead, they are automatically downloaded directly from the Xiph.org standard test media dataset via `wget` commands upon running the first cell of the notebook.

**4. Live Demo System (Required)**
-> Found in: `Run_VMAF_Project.ipynb`
- The Colab notebook functions as the interactive live system. It utilizes a "Smart CLI" that accepts user inputs (custom bitrate values or file paths), runs the compression and VMAF evaluation in near real-time, and outputs a visualized playback video with frame-by-frame VMAF scores stamped on the screen.

**5. Demo Video (Required)**
-> Found in: `demo.mp4`
- A narrated video demonstrating the end-to-end system working.

**6. Presentation Slides (Required)**
-> Found in: `Slide.pptx`
- Contains 10 slides detailing the motivation, approach, architecture, demo screenshots, results, and conclusion.

**7. Experimental Results (Required)**
-> Found in: `final_report.pdf` (Section VII. Results and Analysis)
- All quantitative (Bitrate, VMAF scores) and qualitative (perceptual drop verification) results are fully documented with tables and QoE fluctuation charts.

**9. Team Contribution Statement**
-> N/A (Solo Project)
- This is an individual project completed solely by Tran Diep Linh. There is no team distribution. 
- **Note:** An Agile project management workflow was strictly followed. The detailed Task list, Kanban board, and deadlines are managed via a Notion Workspace, which is documented in the Appendix of the `final_report.pdf`.