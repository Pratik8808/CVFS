CVFS (Custom Virtual File System) is a C-based simulation of a file system that demonstrates fundamental operating-system file-management concepts.

The project implements core file-system components such as Boot Block, Super Block, Inodes, File Table, UAREA, UFDT, file permissions, file descriptors, and dynamic memory allocation.

It provides an interactive command-line shell through which users can initialize the virtual file system, create files, list files, view command documentation, and manage the virtual file-system environment.

Technologies Used
Language: C
Concepts: Operating Systems, File Systems, Data Structures
Data Structures: Singly Linked List
Memory Management: Dynamic Memory Allocation
Interface: Command-Line / Terminal
Architecture
1. Boot Block

Stores information related to the booting and initialization process of the virtual file system.

2. Super Block

Maintains overall file-system information such as:

Total number of inodes
Number of free inodes
3. Inode

Each file is represented using an inode containing information such as:

File name
Inode number
File size
Actual file size
File type
Reference count
Permissions
Data buffer
Link to the next inode
4. DILB – Data Inode List Block

A linked list of inodes is created during initialization. Each inode represents a possible file in the virtual file system.

5. File Table

Maintains information about opened files, including:

Read offset
Write offset
File access mode
Pointer to the corresponding inode
6. UAREA and UFDT

The UAREA (User Area) maintains process-level information and an UFDT (User File Descriptor Table) containing references to opened files.

The project reserves the first three file descriptors and uses the remaining entries for user-created files.

Features
Virtual file-system initialization
Super Block initialization
UAREA initialization
Inode linked-list creation
File creation
File permission management
File descriptor allocation
File existence checking
File listing
Interactive command-line shell
Command help system
Manual page functionality
Error handling using predefined error codes
Dynamic memory allocation for file structures and data buffers

The currently implemented shell supports commands such as help, clear, ls, man, creat, and exit.