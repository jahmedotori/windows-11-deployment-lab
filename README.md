# Enterprise Windows 11 Enterprise (ARM64) Hypervisor Deployment Lab

## Project Overview
This lab documents the engineering deployment, optimization, and validation of a native ARM64 Windows 11 Enterprise virtual workstation on an Apple Silicon M2 environment via the UTM hypervisor. The objective of this lab is to establish a secure, localized client system environment to facilitate enterprise desktop support simulations, local group policy adjustments, and cross-platform network security testing alongside existing Linux assets.

---

## Part 1: Hypervisor Specification & Sizing
To prevent cross-architecture emulation speed degradation, an authentic ARM64 multi-edition Windows 11 installation image was compiled using the CrystalFetch framework, downloading system packages directly from Microsoft's production servers.

**Provisioned Environment Architecture:**
* **Virtualization Core:** Native ARM64 (Hypervisor-accelerated)
* **Resource Allocation:** 4 vCPU Cores | 4096 MB RAM | 64 GB VirtIO Block Storage Pool

![UTM Hardware Allocation Sizing](images/win_install_01_utm_specs.png)

---

## Part 2: Automated Driver Ingestion & Deployment Lifecycle

### 1. Streamlined Driver Integration
Unlike standard installations that trigger a network connection loop during the Out-of-Box Experience (OOBE), this deployment utilized an updated hypervisor container setup. Virtualized Ethernet interface drivers were ingested automatically during the initial boot sequence, allowing for an uninterrupted transition straight through the installation wizard to the localized desktop interface.

### 2. Guest Tools Optimization
To bridge the host-to-guest system interface and unlock full system performance, the SPICE Guest Tools driver package was manually deployed post-boot. This finalized the optimization of virtual Ethernet controllers, audio devices, and dynamic resolution display scaling modules.

![SPICE Guest Tools Installation](images/win_install_02_file_extraction.png)

---

## Part 3: Operational Verification

Following a systematic reboot and the ejection of the installation media image from the hypervisor's virtual optical drive, the system successfully initialized into a high-performance desktop session with active, stable network connectivity.

**Active Operational Enterprise Windows 11 Workspace:**
![Final Operational Desktop](images/win_install_03_desktop_final.png)

---

## Key Skills Demonstrated
* **Hypervisor Resource Provisioning:** Optimizing virtual hardware matrices and storage allocation pools inside UTM for Apple Silicon.
* **Automated Image Customization:** Utilizing compiled ARM64 media layers to streamline operating system deployment and avoid standard driver blocks.
* **Windows Desktop Administration:** Deploying enterprise-tier client configurations and setting up local administrative credentials.
* **Cross-Platform Driver Integration:** Executing system-level SPICE guest extensions to dynamically map display scalers, storage blocks, and network interfaces.

