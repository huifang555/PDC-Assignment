Parallel AES Implementation (PDC Assignment)

📌 Project Overview
This is a Parallel and Distributed Computing (PDC) team assignment focused on implementing and benchmarking the Advanced Encryption Standard (AES) algorithm. The project explores different parallel computing paradigms to optimize AES encryption performance, comparing GPU-accelerated (CUDA) and multi-threaded CPU (OpenMP) approaches against a baseline implementation.

🛠️ Tech Stack
*   **Languages:** C, C++, CUDA, Python
*   **Parallel Frameworks:** NVIDIA CUDA, OpenMP
*   **Tools:** Visual Studio, Python (Pandas, Matplotlib)

📂 File Structure
*   `aes.h`: Header file containing AES definitions and common constants.
*   `aes_cuda.cu`: GPU implementation of AES using NVIDIA CUDA.
*   `aes_openmp.cpp`: CPU multi-threaded implementation of AES using OpenMP.
*   `main.cpp`: Main entry point, handles data generation, execution, and timing benchmarks.
*   `data.py` & `plot_results.py`: Python scripts for generating input datasets and plotting benchmark results.
*   `results.csv`: The output benchmark data.
*   `PDC Assignment.vcxproj`: Visual Studio project file for compilation.

🚀 How to Run
1. Dowload the dataset from data.py
2. Open the `.vcxproj` file in Visual Studio (ensure the CUDA toolkit is installed).
3. Build and run `main.cpp` to execute the benchmarks and generate `results.csv`.
4. Run `python plot_results.py` to visualize the performance metrics.

