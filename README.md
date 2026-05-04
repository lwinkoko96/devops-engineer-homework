# TaskD - DevOps Engineer Homework

## How did you test your pipelines?

I tested the pipelines by creating Jenkins Pipeline jobs and running them from the pipeline repository branches.

### PipelineB

For PipelineB, I configured a Jenkins Pipeline job to use the `TaskB` branch.

I verified that the pipeline completed these steps successfully:

1. Cloned RepoA.
2. Generated a Doxygen configuration file using `doxygen -g Doxyfile`.
3. Updated the Doxygen configuration:
   - `INPUT = src`
   - `GENERATE_HTML = YES`
   - `GENERATE_LATEX = NO`
4. Ran Doxygen.
5. Packaged the generated HTML documentation as `doc.tar.gz`.
6. Archived `doc.tar.gz` as a Jenkins artifact.

### PipelineC

For PipelineC, I configured a Jenkins Pipeline job to use the `TaskC` branch.

I verified that the pipeline completed these steps successfully:

1. Cloned RepoA.
2. Generated and updated the Doxygen configuration.
3. Enabled Doxygen warning log output.
4. Ran Doxygen and generated `doxygen_warnings.log`.
5. Cloned RepoC.
6. Ran the Python parser with the warning log file as a parameter.
7. Generated `doxygen_warnings.csv`.
8. Archived the generated artifacts:
   - `doc.tar.gz`
   - `doxygen_warnings.log`
   - `doxygen_warnings.csv`

## How did you test RepoC Python?

I tested the Python parser locally using a sample Doxygen warning log file.

Sample input file:

```text
src/test.cc:10: warning: Member function is not documented.
This line should be ignored.
src/main.cc:25: warning: Compound class is not documented.
```

Command used:

```bash
python3 parser.py sample_warnings.log
```

Expected CSV output:

```csv
Line,File,Message
10,src/test.cc,Member function is not documented.
25,src/main.cc,Compound class is not documented.
```

The test confirmed that the parser can:

- Accept a warning log file as a command-line parameter.
- Ignore non-standard lines.
- Extract the file path, line number, and warning message.
- Generate a CSV file with `Line`, `File`, and `Message` columns.

## RepoA-doc contains binaries: What is the advantage to use LFS?

Git LFS is useful for storing large binary files outside normal Git history.

The advantages of Git LFS are:

- Keeps the main Git repository smaller.
- Improves clone, fetch, and pull performance.
- Avoids storing large binary file changes directly in Git history.
- Makes large generated files easier to manage.
- Helps prevent the repository from becoming slow over time.

This is useful for generated documentation artifacts such as archives, images, PDFs, and other binary files.

Reference:

- https://git-lfs.github.com/

## How to adjust this repository to support LFS?

To support Git LFS, first install Git LFS:

```bash
git lfs install
```

Then track the binary file types that should be stored with Git LFS:

```bash
git lfs track "*.tar.gz"
git lfs track "*.zip"
git lfs track "*.png"
git lfs track "*.jpg"
git lfs track "*.pdf"
```

This command creates or updates the `.gitattributes` file.

Then commit the `.gitattributes` file:

```bash
git add .gitattributes
git commit -m "Configure Git LFS tracking"
```

After that, binary files matching the tracked patterns can be added and pushed normally:

```bash
git add doc.tar.gz
git commit -m "Add generated documentation artifact"
git push
```

Useful links:

- https://git-lfs.github.com/
- https://git-scm.com/book/en/v2/Customizing-Git-Git-Attributes
- https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage
- https://docs.github.com/en/repositories/working-with-files/managing-large-files/configuring-git-large-file-storage

## Are there other easier alternatives?

Yes. Instead of storing generated binary files in Git, easier alternatives are:

1. **Jenkins Build Artifacts**  
   Store `doc.tar.gz` as a Jenkins archived artifact. This is simple and suitable for CI/CD pipeline outputs.

2. **Object Storage**  
   Upload generated files to AWS S3, Azure Blob Storage, or Google Cloud Storage. This is better for long-term storage.

3. **GitHub Releases**  
   Attach generated documentation archives to GitHub Releases when they are related to a specific version.

4. **GitHub Pages**  
   Publish generated HTML documentation with GitHub Pages so users can browse the documentation directly in a browser.

## Conclusion

For this homework, the generated documentation is archived as a Jenkins artifact. This avoids committing generated binary files into Git.

If binary documentation artifacts must be stored in the repository, Git LFS can be used. However, for CI/CD workflows, Jenkins artifacts, object storage, GitHub Releases, or GitHub Pages are often easier and cleaner alternatives.
