# Rebuild and verify the downloadable resume

The downloadable resume is generated from the maintained LaTeX source in `public/resume.tex`. The repository's Python generator reads that source and produces the PDF using ReportLab. Install the required Python dependency in a suitable local environment before running the generator.

```bash
python3 -m pip install reportlab
python3 scripts/generate-resume.py
```

Review the resulting PDF visually, including page breaks, long links and the last section. A successful script exit does not prove that every line fits cleanly. Compare names, dates and project descriptions with the portfolio data to avoid maintaining contradictory public versions.

Test the actual browser download after publication. Do not replace the PDF with an unrelated export merely because the filename matches. Keep the editable source alongside the artifact so future updates remain reproducible.

## Implementation references

- [scripts/generate-resume.py](../../scripts/generate-resume.py)
- [public/resume.tex](../../public/resume.tex)
- [tests/portfolio.spec.ts](../../tests/portfolio.spec.ts)
