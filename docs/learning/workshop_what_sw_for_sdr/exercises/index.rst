
.. workshop-guide-start

Hands-on Exercises
==================

This page contains the hands-on SDR exercises of the workshop, demonstrating real-world
software-defined radio applications using ADI's SDR platforms.
These exercises showcase the power of reconfigurable software running on specialized hardware,
allowing you to implement complex signal processing algorithms without custom hardware design.

.. workshop-guide-end

Requirements
~~~~~~~~~~~~

.. important::

   **Manual setups only:** download the exercise files before starting —
   :download:`sdr_exercises.zip <sdr_exercises.zip>` — and
   extract the archive to your Desktop to follow along.

   With the **workshop package** (the recommended Linux setup) you do **not** need this
   download: the ``setup`` script installs the exercises to your Desktop automatically.

These exercises can be run on a **Raspberry Pi 5** running Kuiper Linux with the workshop
package installed (recommended), or from a **PC** (Linux or Windows).

**Hardware:**

* **ADALM-Pluto SDR** (required for all exercises)
* **Micro USB cable** to connect the Pluto to your PC
  (see `Pluto Quick Start <https://wiki.analog.com/university/tools/pluto/users/quick_start>`__ for details)
* **Jupiter or Talise SDR** (optional, for exercises that use these platforms)
* **SMA loopback cable** (for loopback exercises)
* **Antennas**: 2.4 GHz or 915 MHz antennas for over-the-air exercises (Doppler radar, etc.)
* **Ethernet cable** (for Jupiter SDR connection)
* **SD cards** (depending on setup)

**Host setup:**

Prepare the system you will run the exercises from — write and boot a Kuiper SD card, or
install the software stack on a Linux or Windows PC:

The RaspberryPi5 image provided for the workshop already has all these prerequisites, so
if that is the case you can skip to the :ref:`setting-up-your-sdr` section.

.. tab-set::

   .. tab-item:: Linux

      .. note::

         **Prefer to set up the stack yourself?** Instead of the package, install the
         dependencies and PyADI-IIO manually:

         .. code-block:: bash

            # Debian/Ubuntu
            sudo apt install python3 python3-pip python3-matplotlib python3-tk gnuradio

            # Install PyADI-IIO (use --break-system-packages on Debian 12+ / Ubuntu 23.04+)
            pip install pyadi-iio

            # Or use a virtual environment (recommended)
            python3 -m venv ~/sdr-venv
            source ~/sdr-venv/bin/activate
            pip install pyadi-iio

         With the manual route, also download the exercise files:
         :download:`sdr_exercises.zip <sdr_exercises.zip>`, and extract them to
         your Desktop.

   .. tab-item:: Windows

      #. Install `Python <https://www.python.org/downloads/>`__ (ensure "Add to PATH" is checked)

      #. Install `libiio <https://github.com/analogdevicesinc/libiio/releases>`__
         (download the latest Windows installer from the releases page).

         .. note::

            These exercises have been tested with libiio v0.26.

      #. Use `Radioconda <https://github.com/ryanvolz/radioconda>`__ to install GNU Radio:

         * Download and install Radioconda from the
           `releases page <https://github.com/ryanvolz/radioconda/releases>`__
         * Open the Radioconda Prompt and install GNU Radio:

           .. code-block:: bash

              conda install gnuradio

      #. Install PyADI-IIO and Matplotlib:

         .. code-block:: bash

            pip install pyadi-iio matplotlib

.. note::

   Connect your SDR hardware (Pluto, Jupiter, or Talise) to your PC before starting
   the exercises.

   The following exercises assume the usage of Visual Studio Code IDE on the Raspberry Pi, but you can use any
   Python IDE or command-line environment on Linux or Windows with the appropriate software installed.

   Generally, the exercises with both a receiver and transmitter counterpart may be run separately (although
   they might yield some warnings) or together with a friend who has the same setup.

.. note::

   The steps below assume the exercises live under ``~/Desktop/exercises``, with one
   numbered folder per exercise, for example ``~/Desktop/exercises/2-sinewave-loopback``.
   If your exercises are in a different location, adjust the paths accordingly.

.. _setting-up-your-sdr:

Setting up your SDR
~~~~~~~~~~~~~~~~~~~

Set up whichever board(s) you plan to use for the exercises — the **ADALM-Pluto**, the
**Jupiter**, or the **Talise**. Each board has to be physically connected to your host and
prepared in software before you run any exercise, so set up only the board(s) you actually
use.

.. figure:: ../images/system_setup.png
   :align: center
   :width: 50em

   Example system setup with the Pluto and Jupiter connected to the host. The Raspberry Pi
   5 shown was used in this version of the workshop, but it is not mandatory — any PC with
   the required software installed works.

Setting up the ADALM-Pluto
^^^^^^^^^^^^^^^^^^^^^^^^^^^

**1. Connect the hardware.**

Connect the ADALM-Pluto to your host computer with the **micro USB cable**. Use the port
labeled **USB** (not **PWR**) — this single connection both powers the Pluto and carries
data.

**2. Update the firmware.**

The exercises assume a recent firmware, so update the Pluto to the **newest firmware
release** before anything else, so the exercises run reliably. Follow the official guide:
`PlutoSDR Firmware Updates <https://wiki.analog.com/university/tools/pluto/users/firmware>`__.

**3. Set the USB Ethernet mode for your host OS.**

All exercises reach the Pluto at its default USB-Ethernet address ``192.168.2.1``. The
Pluto exposes this interface over USB, but the USB-Ethernet protocol that actually works
depends on your host operating system. Set the ``usb_ethernet_mode`` that matches the host
you run the exercises from:

.. tab-set::

   .. tab-item:: Linux (Kuiper or Ubuntu)

      .. note::

         On Kuiper the Pluto's default **RNDIS** mode works out of the box. If the Pluto is
         not reachable at ``192.168.2.1``, make sure it is set to RNDIS

      #. Plug in the Pluto; it mounts as a ``PlutoSDR`` USB mass-storage drive.
      #. Open ``config.txt`` on that drive and, under the ``[SYSTEM]`` section, set:

         .. code-block:: text

            usb_ethernet_mode = rndis

      #. Eject the drive to apply the change (the Pluto reboots).

      **NCM** (CDC-NCM) is also a good option on Linux hosts — if RNDIS gives you
      trouble, set ``usb_ethernet_mode = ncm`` instead. For the full list of modes, see
      `Customizing the Pluto configuration – USB Ethernet Compatibility Mode
      <https://analogdevicesinc.github.io/system-level/tools/pluto/users/customizing/#usb-ethernet-compatibility-modes>`__.

   .. tab-item:: Windows

      Windows works with the Pluto's default **RNDIS** mode. If the Pluto is not reachable
      at ``192.168.2.1``, make sure it is set to RNDIS:

      #. Plug in the Pluto; it mounts as a ``PlutoSDR`` USB mass-storage drive.
      #. Open ``config.txt`` on that drive and, under the ``[SYSTEM]`` section, set:

         .. code-block:: text

            usb_ethernet_mode = rndis

      #. Eject the drive to apply the change (the Pluto reboots).

      For the exact procedure, see
      `Customizing the Pluto configuration – USB Ethernet Compatibility Mode
      <https://analogdevicesinc.github.io/system-level/tools/pluto/users/customizing/#usb-ethernet-compatibility-modes>`__.

.. workshop-guide-start

**1. Confirm the connection.**

.. code-block:: bash

   iio_info -s        # the Pluto should be listed
   ping 192.168.2.1

.. important::

   **Pluto USB Speed Limitation**: USB 2.0 limits data transfer to 20.4 MiB/s,
   which translates to a maximum sample rate of **5.347 MS/s**.
   Keep this in mind when configuring sample rates for your experiments.

.. tip::

   **Pluto address:** the exercises use ``ip:pluto.local`` (mDNS hostname) and
   ``ip:192.168.2.1`` (default USB-Ethernet IP) interchangeably — both refer to the same
   device. Use whichever resolves on your setup. If ``pluto.local`` does not resolve
   (mDNS/Avahi not available), replace it with ``192.168.2.1``, or vice versa.

.. _setting-up-jupiter:
.. _booting-jupiter:

.. workshop-guide-end

Setting up the Jupiter SDR
^^^^^^^^^^^^^^^^^^^^^^^^^^^

**1. Connect the hardware.**

Connect the Jupiter to your host computer with a **micro USB cable** and an **Ethernet
cable**. The exercises reach the Jupiter over the network at ``jupiter.local``.

**2. Prepare the SD card.**

Before booting the Jupiter for the first time, prepare its SD card by building it from the
latest Kuiper release:

#. Flash an SD card with the **newest Kuiper Linux image** (Debian trixie) from the official
   `ADI Kuiper repository <https://github.com/analogdevicesinc/adi-kuiper-gen>`__.

#. Configure the SD card using a **Raspberry Pi** — the Jupiter cannot boot without
   this step, so the commands must be run on a Raspberry Pi first:

   a. Insert the freshly flashed SD card into a Raspberry Pi and boot it.

   b. Run the following configuration commands:

      .. code-block:: bash

         sudo configure-setup.sh jupiter_sdr jupiter_sdr
         sudo hostnamectl set-hostname jupiter

      After the first command, you should see a message similar to:

      .. code-block:: text

         Successfully prepared boot partition for running project jupiter_sdr on jupiter_sdr.

   c. Power off the Raspberry Pi, remove the SD card, and insert it into the Jupiter.

#. Boot the Jupiter with the configured SD card.

**3. Boot and confirm the connection.**

Make sure the back panel **STAT** blue LED is blinking. This indicates the boot stage is
successful. If the LEDs are red, the board is in shut down mode. To start it, press the
push-button once and wait for a blinking pattern.

.. figure:: ../images/jupiter_setup/jupiter_setup_blinking_led.png
   :align: center
   :width: 30em

   Jupiter back panel showing the STAT LED location

Once it is booted, communicate with the Jupiter over SSH:

.. code-block:: bash

   ssh root@jupiter.local
   # Enter "analog" as password when prompted

If you need to reboot the Jupiter (e.g., to close IIO Oscilloscope), you have two methods:

*Method 1: Via SSH*

Open a terminal and run the following commands:

.. code-block:: bash

   ssh root@jupiter.local
   # press Enter and enter "analog" as password
   reboot
   # press Enter

*Method 2: Via Push-Button*

#. Press once the push-button on the back of the Jupiter
#. Wait for the LEDs to turn red
#. Press once more the push-button to boot again
#. Wait for the STAT LED to blink again (blue color)

Setting up the Talise
^^^^^^^^^^^^^^^^^^^^^

The Talise (ADRV9009-ZU11EG) SOM boots from its own SD card and is reached over the network,
like the Jupiter. Preparing it is outside the scope of this workshop — follow the official
documentation:
`ADRV9009-ZU11EG <https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/adrv9009-zu11eg.html>`__.

Once it is up on the network, connect to it and run the Talise exercises the same way as the
other boards.

.. workshop-guide-start

.. _qpsk-console-messaging:

1. Console Messaging (Pluto, Jupiter)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Packet-based QPSK system where messages are transmitted in bursts and displayed on console.
Each packet contains: access key (preamble), payload length, message data, and CRC32 checksum.

.. figure:: images/exercises/pluto_exercises/qpsk_gnuradio/qpsk_point_to_point_schematic.png
   :alt: QPSK Console Messaging Flowgraph
   :align: center
   :width: 40em

   Transmitter and receiver flowgraph for packet-based QPSK.

This exercise requires **two separate devices** — one running the transmitter flowgraph and
one running the receiver flowgraph. Each device needs its own SDR (Pluto or Jupiter) with
antennas attached. In a workshop setting the instructor typically runs the transmitter; if
you want to run both sides yourself, you need two SDRs and two PCs (or two GNU Radio
Companion instances on the same PC, each connected to a different SDR).
For the purpose of this exercise, **we will run a transmitter device** broadcasting
a message, you only have to run the receiver end.

**Pluto**

Follow these steps on the **receiver** device:

#. Attach a receiver antenna to the RX antenna connector and a transmitter antenna to the
   TX antenna connector. Then connect the Pluto to your PC.

   .. figure:: ../images/hw_setup/pluto_qpsk_setup.jpg
      :alt: QPSK Pluto Setup
      :align: center
      :width: 40em

      QPSK Pluto Setup - antennas connected to the RX and TX connectors

#. Open the terminal and navigate to the exercises directory, then launch GNU Radio Companion:

   .. shell::
      :user: analog
      :group: analog
      :show-user:

      $ cd ~/Desktop/exercises
      $ gnuradio-companion

#. In GNU Radio Companion, open **console_message_receiver_pluto.grc** from
   ``~/Desktop/exercises/1-qpsk-console-messaging/pluto/receiver_pluto``.

#. Click the **Execute** button (green arrow) to run the flowgraph.

On the **transmitter** device (the second Pluto), the same steps apply but open
**console_message_transmitter_pluto.grc** from the ``transmitter_pluto`` subfolder instead.

Once both sides are running:

* The **transmitter** window shows the transmitted samples and spectrum.

  .. figure:: images/exercises/pluto_exercises/qpsk_simple/qpsk_tx_plot.png
     :alt: QPSK Console Message TX Plot
     :align: center
     :width: 40em

     Transmitter output — transmitted samples and spectrum

* The **receiver** window shows the received message, spectrum, and QPSK constellation.

  .. figure:: images/exercises/pluto_exercises/qpsk_simple/qpsk_rx_result.png
     :alt: QPSK Console Message Reception
     :align: center
     :width: 40em

     Receiver output — received message, spectrum, and QPSK constellation

Click the **Stop** button (red square) on each device when finished.


.. collapsible:: Jupiter

   Same as Pluto, with minimal code changes for Jupiter.

   Follow these steps on the **receiver** device:

   #. Attach a receiver antenna to the RX antenna connector and a transmitter antenna to the
      TX antenna connector.

      .. figure:: ../images/hw_setup/jupiter_psk_setup.png
         :alt: Jupiter SDR Hardware Setup for Console Messaging
         :align: center
         :width: 40em

         Jupiter SDR setup - antennas connected to the RX and TX connectors

   #. Open the terminal and launch GNU Radio Companion:

      .. shell::
         :user: analog
         :group: analog
         :show-user:

         $ cd ~/Desktop/exercises
         $ gnuradio-companion

   #. In GNU Radio Companion, open **console_message_receiver_jupiter.grc** from
      ``~/Desktop/exercises/1-qpsk-console-messaging/jupiter/receiver_jupiter``.

   #. Click the **Execute** button (green arrow) to run the flowgraph.

   On the **transmitter** device, open **console_message_transmitter_jupiter.grc** from the
   ``transmitter_jupiter`` subfolder instead.

   Once both sides are running, observe the received message displayed in the **msg_rx
   variable** on the receiver console, along with the constellation diagram showing the QPSK
   signal quality.

   Click the **Stop** button (red square) on each device when finished.

.. _sinewave-loopback:

2. Transmit and receive a complex sinusoid (Sinewave Loopback)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

What is the easiest way to validate the basic functionalities of an SDR and analyze performance metrics?

.. important::

   Add a loopback cable between TX and RX channels, transmit a complex sinusoid, and look at the
   spectrum on the receive side.


Through this basic test:

* Verify if the up-conversion and down-conversion are accurate
* See how clean the received spectrum is (Image Rejection, LO leakage, Spurs, SNR, SFDR)
* Confirm that the software, HDL, and hardware work properly
* Play with attributes to understand what "knobs" can be tweaked and how
* Validate proper integration of the controls in your application

The following subsections demonstrate different implementations of this exercise using various tools and platforms.

Using Scopy (Pluto)
^^^^^^^^^^^^^^^^^^^

First, we will take a look at the signal and the device attributes using the Scopy app.

Connect Pluto to your machine (RPI, PC) and open Scopy from
**Applications > Analog Devices Tools**:

.. figure:: ../images/analysis_control_eval/open_scopy.png
   :align: center
   :width: 30em

   Opening Scopy from the Applications menu in Kuiper Linux

When first opened, if Pluto is connected, the scan feature should already detect the AD936X
device and display it at the top. Click on the device, then click **Connect**.

.. figure:: ../images/analysis_control_eval/connect_pluto_scopy.png
   :align: center
   :width: 40em

   AD936X device detected in Scopy and the Connect button

On the side, there are multiple windows. Let's go to the **ADC - Time-domain** window and
start a plot (it is likely that the signal will be noisy).

.. important::

   Make sure the provided loopback cable is connected between the RX and TX channels.

.. figure:: ../images/analysis_control_eval/time_plot_run.png
   :align: center
   :width: 40em

   Scopy ADC time-domain plot, started with the Run button

Next, let's modify the attributes so that we have a clear signal. Click the AD936X window on
the side and a series of attributes for the device should appear. We will modify 
the LO for the receiver and transmitter side to be the same:

.. figure:: ../images/analysis_control_eval/tx_lo_set_scopy.png
   :align: center
   :width: 30em

   Editing the TX LO frequency in the AD936X window

.. figure:: ../images/analysis_control_eval/pluto_attributes_set.png
   :align: center
   :width: 30em

   RX and TX LO frequencies set to the same value

Then, in the **DAC** window, the "MODE" must be set from buffer to DDS. Once that is done,
below should appear the TX DDS configuration settings, where we want to select `One CW Tone`,
set the frequency to 0.1 and the scale to -30dB:

.. figure:: ../images/analysis_control_eval/dac_settings_scopy.png
   :align: center
   :width: 40em

   Scopy DAC window with DDS mode and a single CW tone configured

Now, if we go back to the time-domain plot, there should be a more clear signal.

Last but not least, we should take a look at the Frequency-Domain plot and let's also
enable the Genalyzer view, to visualize the additional information provided by the Genalyzer
library.

.. figure:: ../images/analysis_control_eval/fft_complex_plot.png
   :align: center
   :width: 40em

   Scopy complex FFT plot of the received tone

.. figure:: ../images/analysis_control_eval/fft_complex_genalyzer.png
   :align: center
   :width: 30em

   Complex FFT plot with the Genalyzer measurements enabled

As a little extra, Scopy has a Waterfall Plot view, which can be opened from the right side
menu, by clicking on `General Settings` in the top left corner and then enabling 'Waterfall Plot'.

.. figure:: ../images/analysis_control_eval/waterfall_scopy.png
   :align: center
   :width: 40em

   Scopy FFT plot with the Waterfall Plot enabled

Using PyADI-IIO (Pluto, Jupiter, Talise)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**Pluto**

The Python script performs the following steps:

#. **Configure SDR** - Set up the radio parameters (sample rate, center frequency, gain, etc.)
#. **Create a discrete complex sinusoid** - Generate the I/Q samples mathematically
#. **Call tx() to transmit** - Send the created sinusoid as I and Q data
#. **Call rx() to receive** - Capture the I and Q data from the receiver
#. **Plot the received sinusoid** - Visualize the results

**1. Configure SDR:**

.. code-block:: python
   :linenos:

   import adi
   import numpy as np

   sdr = adi.Pluto("ip:pluto.local")  # Create Radio object

   sample_rate = 3000000  # Sample rate in Hz
   center_freq = 915000000  # Center frequency in Hz
   num_samps = 100000  # Number of samples

   # Configure TX
   sdr.tx_lo = center_freq
   sdr.tx_hardwaregain_chan0 = -10  # TX attenuation in dB
   sdr.tx_cyclic_buffer = True

   # Configure RX
   sdr.rx_lo = center_freq
   sdr.sample_rate = sample_rate
   sdr.rx_rf_bandwidth = sample_rate
   sdr.rx_buffer_size = num_samps
   sdr.gain_control_mode_chan0 = "slow_attack"

**2. Create a discrete complex sinusoid:**

.. code-block:: python
   :linenos:
   :lineno-start: 25

   frequency = 20000  # 20 kHz sinusoid
   fs = int(sdr.sample_rate)
   N = num_samps
   t = np.arange(N) / fs
   samples = 0.5 * np.exp(2.0j * np.pi * frequency * t)

**3. Call tx() to transmit:**

Using PyADI-IIO, only this function needs to be called to start transmitting:

.. code-block:: python
   :linenos:
   :lineno-start: 31

   sdr.tx(samples)

**4. Call rx() to receive:**

Only this function needs to be called to receive:

.. code-block:: python
   :linenos:
   :lineno-start: 33

   rx_samples = sdr.rx()

.. note::

   If you run the example multiple times, the RX capture will have a different phase shift
   compared with TX each time. Even if the LO is the same, there are frequency dividers on
   each channel with random phase shift for each run.

Follow the next steps:

#. Make the loopback setup using Pluto with TX connected to RX via an SMA cable and connect it to your PC.

   .. figure:: ../images/hw_setup/pluto_loopback_setup.jpg
      :align: center
      :width: 20em

      Pluto SDR with loopback cable connecting TX to RX

#. Open the exercises folder
   (``cd ~/Desktop/exercises``).

#. Go to the ``~/Desktop/exercises/2-sinewave-loopback/python`` folder.

#. Open a terminal in this folder and type:

   .. code-block:: bash

      code python_loopback_sine_pluto.py

   The Visual Studio Code editor will open with the script.

   .. figure:: ../images/analysis_control_eval/vscode_open.png
      :alt: Sinewave loopback script opened in Visual Studio Code
      :align: center
      :width: 40em

      The sinewave loopback script opened in Visual Studio Code

#. To run the script, type the following in the same terminal:

   .. code-block:: bash

      python3 python_loopback_sine_pluto.py

#. After running the script, the TX and RX plots appear:

   .. figure:: images/exercises/pluto_exercises/sinewave_loopback/sinewave_loopback_plot.png
      :alt: Sinewave Loopback Plot
      :align: center
      :width: 40em

      TX and RX time domain, FFT, and constellation plots for Pluto sinewave loopback

#. To zoom on a plot, you can use the zoom option as depicted below. Encircle holding left click the area you want to zoom.
   On this example, if you zoom at the figure below on the received signal, you should see a harmonic at 20KHz.

   .. figure:: images/exercises/pluto_exercises/sinewave_loopback/zoom_plot.png
      :alt: Zoom on Plot
      :align: center
      :width: 40em

      Zoom on the plot to see the harmonic at 20KHz

#. To stop running the Python script (if you want to run it again or run another script),
   stop it by closing the window.


.. collapsible:: Jupiter

   Only the "Configure SDR" section changes compared to Pluto.

   Follow these steps:

   #. Make the loopback setup using Jupiter with TX1A connected to RX1A via an SMA cable.

      .. figure:: ../images/hw_setup/jupiter_loopback_setup.png
         :align: center
         :width: 30em

         Jupiter SDR with loopback cable connecting TX1A to RX1A

   #. Go to ``~/Desktop/exercises/2-sinewave-loopback/python`` and open **python_loopback_sine_jupiter.py**
      using **Visual Studio Code IDE**.

   #. Observe the "Configure SDR" section for Jupiter using ``adi.adrv9002``:

      .. code-block:: python
         :linenos:
         :lineno-start: 1
         :class: code-spaced

         import adi
         import numpy as np

         # Configure SDR
         sdr = adi.adrv9002(uri="ip:jupiter.local")  # Create Radio

         frequency = 15360  # 15.360 KHz sinusoid to be transmitted
         center_freq = 915000000  # Hz
         sample_rate = sdr.rx0_sample_rate
         num_samps = int((sample_rate)/frequency)

         sdr.rx_ensm_mode_chan0 = "rf_enabled"
         sdr.tx_hardwaregain_chan0 = -5
         sdr.rx_hardwaregain_chan0 = 0
         sdr.tx_ensm_mode_chan0 = "rf_enabled"
         sdr.tx_cyclic_buffer = True
         sdr.tx_buffer_size = num_samps
         sdr.rx_buffer_size = num_samps
         sdr.tx0_lo = center_freq
         sdr.rx0_lo = center_freq

   #. Run the script from the terminal with ``python3 python_loopback_sine_jupiter.py``.

   #. Observe the output plots showing transmitted and received sinusoid.

      .. figure:: images/exercises/jupiter_exercises/sinewave_loopback/sinewave_loopback_python_plot.png
         :align: center
         :width: 40em

         TX and RX time domain, FFT, and constellation plots for Jupiter sinewave loopback

   #. Close all plot windows to stop.

   #. In this example, a sinusoid at 15.360 KHz is transmitted and received (chosen to have an integer
      number of periods at the sample rate of 15.36 Msps).


.. collapsible:: Talise

   .. note::

      The Talise (ADRV9009-ZU11EG) exercise uses the **same PyADI-IIO script** as the Pluto and
      Jupiter versions — you only need to change a few lines (the radio object and its IP
      address). Start from the Pluto or Jupiter script and edit the "Configure SDR" section as
      shown below.

   Follow these steps:

   #. Go to ``~/Desktop/exercises/2-sinewave-loopback/python`` and open **python_loopback_sine_talise_zu11eg.py**
      using **Visual Studio Code IDE**.

   #. Make the following hardware setup with TX1A_P/N connected to RX1A_P/N via loopback cables.

   #. Observe the "Configure SDR" section for Talise:

      .. code-block:: python
         :linenos:
         :lineno-start: 4
         :class: code-spaced

         # Configure properties
         sample_rate = 30720000  # Sample rate
         center_freq = 2000000000  # Center frequency
         num_samps = 100000  # Number of samples per call to rx()
         frequency = 3000000  # Frequency of complex sinusoid
         fc0 = int(center_freq / (sample_rate / 2) * 2**15)  # Digital frequency for TX1

         # Create radio object
         sdr = adi.adrv9009_zu11eg("ip:10.48.65.182")  # IP address of Talise

         # Configure Tx properties
         sdr.tx_hardwaregain_chan0 = -10  # TX attenuation in dB
         sdr.tx_enabled_channels = [0]
         sdr.dds_single_tone(fc0, 0.8, 0)  # Generate tone: freq, scale, channel

         # Configure Rx properties
         sdr.gain_control_mode_chan0 = "slow_attack"
         sdr.rx_enabled_channels = [0]
         sdr.rx_buffer_size = num_samps

   #. Run the script from the terminal with ``python3 python_loopback_sine_talise_zu11eg.py``. Stop it by closing the window.

   #. Observe the output plots showing transmitted and received signals.


**Scopy**

For Scopy usage with Pluto, see the
`Pluto Quick Start Guide <https://analogdevicesinc.github.io/adi-documentation/tools/pluto/users/quick_start.html>`_.

Using GNU Radio (Pluto, Jupiter)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**Pluto**

This exercise implements the sinewave loopback using GNU Radio Companion with interactive sliders
for real-time parameter adjustment.

Follow these steps:

#. Make the loopback setup using Pluto with TX connected to RX via an SMA cable and connect it to your PC.

   .. figure:: ../images/hw_setup/pluto_loopback_setup.jpg
      :align: center
      :width: 20em

      Pluto SDR with loopback cable connecting TX to RX

#. Open the terminal by pressing **Ctrl + Alt + T** and launch GNU Radio Companion:

   .. shell::
      :user: analog
      :group: analog
      :show-user:

      $ gnuradio-companion

#. In GNU Radio Companion, open **sinewave_loopback_pluto.grc** from
   ``~/Desktop/exercises/2-sinewave-loopback/gnu-radio``.

   .. figure:: images/exercises/pluto_exercises/sinewave_loopback/gnuradio_sinewave_loopback.png
      :align: center
      :width: 45em

      GNU Radio flowgraph for sinewave loopback with Pluto TX and RX blocks

#. To run the flowgraph, click the **Execute** button (green arrow) from the top toolbar.

   .. figure:: images/exercises/pluto_exercises/doppler_radar/run_grc.png
      :align: center
      :width: 45em

      Click the green arrow (Execute) button to run the flowgraph

#. Observe the output plots showing transmitted/received samples, spectrum, and constellation diagram.
   Use the sliders to adjust parameters in real-time:

   * **Frequency slider**: Changes the offset frequency of the transmitted sinusoid
   * **RX Gain slider**: Controls receiver gain
   * **TX Attenuation slider**: Controls transmit power

   .. figure:: images/exercises/pluto_exercises/sinewave_loopback/gnuradio_sinewave_loopback_result.png
      :align: center
      :width: 45em

      Output plots showing transmitted/received samples, spectrum, and constellation with
      interactive sliders for frequency, TX attenuation, and RX gain

#. Click the **Stop** button (red square) or close the window when finished.


.. collapsible:: Jupiter

   This exercise implements the same complex sinusoid loopback using GNU Radio Companion's visual flowgraph environment instead of Python code.

   Follow these steps:

   #. Make the following hardware setup using Jupiter SDR with TX1A connected to RX1A via loopback cable.

      .. figure:: ../images/hw_setup/jupiter_loopback_setup.png
         :alt: Jupiter SDR Hardware Setup
         :align: center
         :width: 40em

         Jupiter SDR setup with TX1A connected to RX1A via loopback cable

   #. Open the terminal and launch GNU Radio Companion:

      .. shell::
         :user: analog
         :group: analog
         :show-user:

         $ cd ~/Desktop/exercises
         $ gnuradio-companion

   #. In GNU Radio Companion, open **sinewave_loopback_jupiter.grc** from
      ``~/Desktop/exercises/2-sinewave-loopback/gnu-radio``.

   #. Observe the flowgraph structure showing the transmitter and receiver chains:

      .. figure:: images/exercises/jupiter_exercises/sinewave_loopback/sinewave_loopback_gnuradio_schematic.png
         :alt: GNU Radio Flowgraph for Jupiter Sinewave Loopback
         :align: center
         :width: 45em

         GNU Radio flowgraph for sinewave loopback with Jupiter TX and RX blocks

   #. Click the **Execute** button (green arrow) to run the flowgraph.

   #. Observe the output plots showing transmitted/received samples, spectrum, and constellation diagram.

      .. figure:: images/exercises/jupiter_exercises/sinewave_loopback/sinewave_loopback_gnuradio_plot.png
         :alt: GNU Radio Output Plots
         :align: center
         :width: 45em

         Output plots showing transmitted/received samples, spectrum, and constellation diagram

   #. Use the sliders to adjust parameters in real-time:

      * **Frequency slider**: Changes the offset frequency of the complex sinusoid
      * **TX Attenuation slider**: Controls transmit power
      * **RX Gain slider**: Controls receiver gain

   #. Click the **Stop** button (red square) when finished.


.. collapsible:: Jupiter (Double Loopback)

   This exercise demonstrates a double loopback configuration using both TX/RX channel pairs on Jupiter.

   Follow these steps:

   #. Make the following double loopback hardware setup using Jupiter SDR with TX1A connected to RX1A
      and TX2A connected to RX2A via loopback cables.

      .. figure:: ../images/hw_setup/jupiter_double_loopback_setup.png
         :alt: Jupiter SDR Double Loopback Setup
         :align: center
         :width: 40em

         Jupiter SDR setup with double loopback: TX1A→RX1A and TX2A→RX2A

   #. Go to ``~/Desktop/exercises/2-sinewave-loopback/python`` and open **python_loopback_sine_jupiter.py**
      using **Visual Studio Code IDE**.

   #. Observe that the script uses ``adi.adrv9002`` for Jupiter:

      .. code-block:: python
         :linenos:
         :lineno-start: 1
         :class: code-spaced

         import adi
         import numpy as np

         # Configure SDR
         sdr = adi.adrv9002(uri="ip:jupiter.local")  # Create Radio

         frequency = 15360  # 15.360 KHz sinusoid to be transmitted
         amplitude = 0.5
         center_freq = 915000000  # Hz
         sample_rate = sdr.rx0_sample_rate
         num_samps = int((sample_rate)/frequency)

         sdr.rx_ensm_mode_chan0 = "rf_enabled"
         sdr.rx_ensm_mode_chan1 = "rf_enabled"
         sdr.tx_hardwaregain_chan0 = -5
         sdr.tx_hardwaregain_chan1 = -5
         sdr.rx_hardwaregain_chan0 = 0
         sdr.rx_hardwaregain_chan1 = 0
         sdr.tx_ensm_mode_chan0 = "rf_enabled"
         sdr.tx_ensm_mode_chan1 = "rf_enabled"
         sdr.tx_cyclic_buffer = True
         sdr.tx_buffer_size = num_samps
         sdr.rx_buffer_size = num_samps
         sdr.tx0_lo = center_freq
         sdr.tx1_lo = center_freq
         sdr.rx0_lo = center_freq
         sdr.rx1_lo = center_freq

   #. Run the script from the terminal with ``python3 python_loopback_sine_jupiter.py``.

   #. Observe the output plots showing transmitted and received signals on both channels:

      .. figure:: images/exercises/jupiter_exercises/sinewave_loopback/sinewave_loopback_python_plot.png
         :alt: Python Sinewave Loopback Output
         :align: center
         :width: 45em

         Output plots showing transmitted and received sinusoid on both RX channels

   #. Close all plot windows to stop.


Debugging and Tweaking IIO Attributes
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This DataX exercise teaches you how to interact with the **Industrial I/O (IIO) subsystem** at a low level, giving you direct control over hardware attributes. Understanding IIO attributes is essential for debugging SDR issues, optimizing performance, and integrating SDR control into custom applications.

Every high-level API (PyADI-IIO, GNU Radio, MATLAB, Scopy) ultimately reads and writes these IIO attributes through the Linux kernel. By learning to manipulate them directly, you gain:

* **Debugging skills**: Identify whether issues are in your application or the hardware layer
* **Fine-grained control**: Access parameters not exposed by high-level APIs
* **Integration knowledge**: Understand how to integrate SDR control into any application
* **Troubleshooting ability**: Verify attribute values when behavior seems unexpected

**Ways to Access IIO Attributes:**

Today's exercises will use:

#. :adi:`PyADI-IIO <pyadi-iio>`: Python library for SDR control
#. :adi:`libiio <libiio>` utilities: Command-line tools (``iio_attr``, ``iio_info``)
#. :adi:`Scopy <scopy>`: Visual instrument and debugging interface (see the
   `official Scopy documentation <https://wiki.analog.com/university/tools/m2k/scopy>`__
   for a complete guide)

This exercise demonstrates these approaches using the RX gain attribute as an example.

**Using PyADI-IIO to Read/Write Attributes**

**Why This Approach:** Python scripts provide programmatic access to IIO attributes, making it easy to automate configuration, log values, and integrate SDR control into larger applications.

The script for this exercise, ``iio_explore_pyadi.py``, does more than read and write one
attribute: it sets the RX gain, captures data with that setting, and then uses the
`Genalyzer <https://analogdevicesinc.github.io/genalyzer/master/>`__ library to measure the
effect on the received spectrum (SNR, SFDR, noise floor), so you can see what tweaking an
attribute actually does to the signal.

.. important::

   Make sure the provided loopback cable is connected between the RX and TX channels —
   the script transmits a test tone and measures it on the receiver.

   .. figure:: ../images/hw_setup/pluto_loopback_setup.jpg
      :align: center
      :width: 20em

      Pluto SDR with loopback cable connecting TX to RX

.. note::

   The script needs the ``genalyzer`` and ``matplotlib`` Python packages. They are already
   installed on the workshop Raspberry Pi 5 image and by the workshop package. On a manual
   setup, install them with:

   .. code-block:: bash

      pip install "genalyzer[fftw]" matplotlib

**Steps:**

#. Open a terminal from the taskbar:

   .. figure:: ../images/analysis_control_eval/terminal_kuiper.png
      :align: center
      :width: 40em

      Terminal icon in the Kuiper Linux taskbar

#. Navigate to the IIO context exercises folder:

   .. shell::
      :user: analog
      :group: analog
      :show-user:

      $ cd ~/Desktop/exercises/3-debugging-and-tweaking-iio-attributes

#. Open the IIO exploration script in VScode IDE:

   .. shell::
      :user: analog
      :group: analog
      :show-user:

      $ code iio_explore_pyadi.py

   Or right-click ``iio_explore_pyadi.py`` → Open with → **Visual Studio Code**

#. Run the script from the terminal with ``python3 iio_explore_pyadi.py``.

#. Read the gain values and the measurement summary printed in the terminal, then press
   **Enter** to display the FFT plot.

#. Close the plot window to end the script.

**How the Script Works:**

The script goes through five stages:

#. **Connect and configure the radio.** A PyADI-IIO ``adi.Pluto`` object is created, which
   opens the IIO context. Each assignment below is a write to an IIO attribute of the
   ``ad9361-phy`` device. The RX and TX LO are set to the same frequency so that the
   transmitted tone lands inside the receive band:

   .. code-block:: python
      :linenos:
      :lineno-start: 6
      :class: code-spaced

      sample_rate = 2e6      # Hz
      center_freq = 915e6    # Hz, same LO for TX and RX so the tone lands in the RX band
      tone_freq = 200e3      # Hz, offset of the test tone from the LO
      nfft = 4096            # FFT size
      navg = 4               # number of FFTs averaged together
      adc_bits = 12          # Pluto (AD9363) ADC resolution

      sdr = adi.Pluto(uri="ip:192.168.2.1")
      sdr.sample_rate = int(sample_rate)
      sdr.rx_lo = int(center_freq)
      sdr.tx_lo = int(center_freq)
      sdr.rx_rf_bandwidth = int(sample_rate)
      sdr.tx_rf_bandwidth = int(sample_rate)
      sdr.rx_buffer_size = nfft * navg

   .. note::

      The script connects to the Pluto at its default USB network address,
      ``ip:192.168.2.1``. If your Pluto uses a different address, change the ``uri``.

#. **Transmit a test tone.** The FPGA DDS generates a single 200 kHz tone, so there is a
   known signal to measure. The TX attenuation is set to -30 dB to avoid overdriving the
   receiver through the cable:

   .. code-block:: python
      :linenos:
      :lineno-start: 21
      :class: code-spaced

      # Transmit a test tone from the FPGA DDS, so there is a signal to measure
      sdr.tx_hardwaregain_chan0 = -30
      sdr.dds_single_tone(int(tone_freq), 0.5)

#. **Read and write the RX gain attributes.** This is the core of the exercise. The gain
   control mode is first switched to ``manual`` — in the automatic (AGC) modes the
   transceiver chooses the gain itself, so a manually written value is not used. The gain
   is then read, written, and read back to verify that the hardware accepted it:

   .. code-block:: python
      :linenos:
      :lineno-start: 25
      :class: code-spaced

      # Set the RX gain control to manual
      sdr.gain_control_mode_chan0 = 'manual'
      print("RX gain control mode: " + sdr.gain_control_mode_chan0)

      # Set the RX hardware gain for Pluto
      print("RX gain before: " + str(sdr.rx_hardwaregain_chan0))
      sdr.rx_hardwaregain_chan0 = 15
      print("RX gain after: " + str(sdr.rx_hardwaregain_chan0))

   These two properties map to the ``gain_control_mode`` and ``hardwaregain`` attributes
   of the ``voltage0`` input channel of ``ad9361-phy`` — the same attributes you will
   access with ``iio_attr`` and through sysfs later in this exercise.

#. **Capture data.** A few buffers are read and discarded so that the new settings have
   settled, then one buffer is kept. The actual sample rate is read back from the hardware,
   and the DDS and the RX buffer are released:

   .. code-block:: python
      :linenos:
      :lineno-start: 34
      :class: code-spaced

      # Capture: throw away a few buffers so the new settings have settled
      for _ in range(10):
          sdr.rx()
      rx_samples = sdr.rx()
      fs = float(sdr.sample_rate)  # the rate the hardware actually runs at

      sdr.disable_dds()
      sdr.rx_destroy_buffer()

#. **Analyze the spectrum with Genalyzer.** The raw I and Q ADC codes are turned into an
   averaged, windowed FFT scaled to dBFS. A Fourier analysis is then configured: the
   largest tone is tagged as the carrier (signal), harmonics up to the 3rd are tracked,
   and the bins around DC are kept out of the noise calculation because they contain the
   LO leakage:

   .. code-block:: python
      :linenos:
      :lineno-start: 43
      :class: code-spaced

      # FFT of the raw ADC codes, scaled to dBFS
      i_codes = np.real(rx_samples).astype(np.int16)
      q_codes = np.imag(rx_samples).astype(np.int16)
      fft_cplx = gn.fft(i_codes, q_codes, adc_bits, navg, nfft, gn.Window.BLACKMAN_HARRIS,
                        gn.CodeFormat.TWOS_COMPLEMENT)

      # Fourier analysis: the largest tone is the carrier, everything else is spur or noise
      key = "fa"
      gn.mgr_remove(key)
      gn.fa_create(key)
      gn.fa_fsample(key, fs)
      gn.fa_fdata(key, fs)
      gn.fa_max_tone(key, "A", gn.FaCompTag.SIGNAL, 4)
      gn.fa_hd(key, 3)                   # track harmonics up to the 3rd
      gn.fa_ssb(key, gn.FaSsb.DEFAULT, 4)
      gn.fa_ssb(key, gn.FaSsb.DC, 4)     # keep the DC / LO leakage bins out of the noise
      results = gn.fft_analysis(key, fft_cplx, nfft, gn.FreqAxisType.DC_CENTER)

   The rest of the script prints a summary of the results and plots the spectrum.

**What You'll See:**

The terminal first shows the gain attributes being read and written, followed by the
Genalyzer summary. The measured values (shown as ``...`` below) depend on your setup:

.. code-block:: text

   RX gain control mode: manual
   RX gain before: ...
   RX gain after: 15
   analysistype: ...
   signaltype: ...
   nfft: 4096.000
   datasize: ...
   fbin: ...
   fdata: ...
   fsample: ...
   fshift: ...
   fsnr: ...
   snr: ...
   sinad: ...
   sfdr: ...
   abn: ...
   nsd: ...
   carrierindex: ...
   maxspurindex: ...
   ab_width: ...
   Press Enter to display the FFT plot...

The most useful entries of the summary are:

.. list-table::
   :header-rows: 1
   :widths: 15 15 70

   * - Key
     - Unit
     - Meaning
   * - ``snr``
     - dB
     - Signal-to-Noise Ratio: power of the carrier relative to the noise
   * - ``sinad``
     - dB
     - Signal-to-Noise-and-Distortion: carrier relative to noise plus distortion
   * - ``sfdr``
     - dBc
     - Spurious-Free Dynamic Range: carrier relative to the largest spur
   * - ``fsnr``
     - dB
     - Full-scale SNR: the SNR the signal would have if it were at full scale
   * - ``abn``
     - dBFS
     - Average Bin Noise: the average noise level of one FFT bin
   * - ``nsd``
     - dBFS/Hz
     - Noise Spectral Density: the noise power normalized to a 1 Hz bandwidth
   * - ``fbin``
     - Hz
     - Width of one FFT bin (sample rate divided by the FFT size)
   * - ``carrierindex``, ``maxspurindex``
     - —
     - Order indices identifying which analyzed tone is the carrier and which is the
       largest spur

After pressing **Enter**, a plot of the received spectrum opens. It shows:

* the RX spectrum in dBFS, centered on the LO, with the test tone at +200 kHz
* a green marker on the carrier and a red marker on the largest spur
* a dashed line at the average bin noise level
* a box with the SNR, SINAD, SFDR, FSNR, ABN and NSD values
* the RX gain that was used, in the plot title

These are the same measurements that Scopy displayed in the Genalyzer view of the FFT plot
in the previous section, now computed from your own script.

**Experiments to Try:**

#. Change the RX gain on line 31 (for example to ``0``, ``30`` and ``50``) and run the
   script again each time. Watch how the carrier level, the noise floor and the SNR change.
#. Keep increasing the gain until the receiver starts to saturate: the carrier approaches
   0 dBFS, more spurs appear, and the SFDR gets worse.
#. Change ``tone_freq`` and check that the carrier marker moves to the new offset.
#. Change the TX attenuation on line 22 (for example to ``-10`` or ``-50``) and compare
   the effect with changing the RX gain.

**Key Insight:** PyADI-IIO provides a Python-friendly interface to IIO attributes. Under the hood, it's reading and writing the same kernel attributes you'll access with the other tools — and because it is plain Python, the captured data can be handed straight to analysis libraries such as Genalyzer to quantify the effect of each change.

**Using iio_attr Command-Line Utility**

**Why This Approach:** The ``iio_attr`` command-line tool provides immediate access to IIO attributes without writing code. It's ideal for:

* Quick verification of settings
* Shell script automation
* Debugging when GUI tools aren't available
* Understanding the raw IIO interface

**Steps:**

#. Read the current RX gain value:

   .. shell::
      :user: analog
      :group: analog
      :show-user:

      $ iio_attr -u ip:pluto.local -c -i ad9361-phy 'voltage0' hardwaregain

   **What this command does:**

   * ``-u ip:pluto.local``: Connect to Pluto via network (use ``-u usb:`` for USB connection)
   * ``-c``: Access channel-specific attributes
   * ``-i ad9361-phy``: Target the AD9361 RF transceiver device
   * ``'voltage0'``: Select RX1 channel (voltage0 = RX1, voltage1 = RX2)
   * ``hardwaregain``: The attribute name

   **Expected Output:**

   .. code-block:: text

      15

   This shows the value you set in the previous PyADI-IIO exercise (15 dB).

#. Set RX gain to 5 dB:

   .. shell::
      :user: analog
      :group: analog
      :show-user:

      $ iio_attr -u ip:pluto.local -c -i ad9361-phy 'voltage0' hardwaregain 5

   **Expected Output:**

   .. code-block:: text

      5

   The tool automatically reads back and displays the new value after writing it.

#. Experiment with other attributes:

   * List all available devices:

     .. shell::
        :user: analog
        :group: analog
        :show-user:

        $ iio_attr -u ip:pluto.local -d

   * List all attributes for ad9361-phy device:

     .. shell::
        :user: analog
        :group: analog
        :show-user:

        $ iio_attr -u ip:pluto.local -d ad9361-phy

   * List all channel attributes for voltage0:

     .. shell::
        :user: analog
        :group: analog
        :show-user:

        $ iio_attr -u ip:pluto.local -c -i ad9361-phy 'voltage0'

**Key Insight:** The ``iio_attr`` utility exposes the raw IIO interface. Every attribute you see
here can also be accessed through PyADI-IIO, GNU Radio, MATLAB, or Scopy - they all use the same
underlying IIO layer.

**Using iio_info to Explore the IIO Context**

The ``iio_info`` command provides a quick overview of all devices, channels, and attributes
available in an IIO context. This is useful for discovering what's available on your SDR.

**Steps:**

#. List all devices and their attributes:

   .. shell::
      :user: analog
      :group: analog
      :show-user:

      $ iio_info -u ip:pluto.local

   This command outputs the complete IIO context structure, including:

   * All IIO devices (ad9361-phy, cf-ad9361-lpc, cf-ad9361-dds-core-lpc, etc.)
   * All channels for each device
   * All attributes for each channel and device

#. For a more compact view, you can filter the output:

   .. shell::
      :user: analog
      :group: analog
      :show-user:

      $ iio_info -u ip:pluto.local | grep -E "iio:device|Channel"

**Using Direct Filesystem Access (sysfs)**

IIO attributes are exposed through the Linux sysfs filesystem. You can read and write them
directly using standard shell commands. To do this, you log into the **Linux operating system
running inside the Pluto** itself via SSH — the Pluto runs a minimal embedded Linux that
exposes its hardware through sysfs.

**Steps:**

#. SSH into the Pluto's internal Linux OS:

   .. shell::
      :user: analog
      :group: analog
      :show-user:

      $ ssh root@pluto.local

   Default password: ``analog``

#. Navigate to the IIO devices directory:

   .. shell::
      :user: root
      :group: root
      :show-user:

      $ cd /sys/bus/iio/devices/

#. List available devices:

   .. shell::
      :user: root
      :group: root
      :show-user:

      $ ls -la

   You'll see devices like ``iio:device0``, ``iio:device1``, etc.

#. Read an attribute value directly:

   .. shell::
      :user: root
      :group: root
      :show-user:

      $ cat /sys/bus/iio/devices/iio:device0/in_voltage0_hardwaregain

#. Write an attribute value:

   .. shell::
      :user: root
      :group: root
      :show-user:

      $ echo 10 > /sys/bus/iio/devices/iio:device0/in_voltage0_hardwaregain

#. Verify the change:

   .. shell::
      :user: root
      :group: root
      :show-user:

      $ cat /sys/bus/iio/devices/iio:device0/in_voltage0_hardwaregain

**Key Insight:** Direct filesystem access is useful for embedded applications, shell scripts,
or when you need the lowest-level access to IIO attributes without any library overhead.


3. Waterfall monitoring using skills
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

A **waterfall** display is a standard first view for exploring a band, verifying a transmitter
and diagnosing problems in an RF link because it shows how the spectrum changes over time.
A conventional spectrum plot shows signal power against frequency at a single instant,
so anything brief or intermittent is easily missed. The waterfall stacks successive spectra
into a scrolling image, with frequency on one axis, time on the other, and signal strength shown
as colour. This makes short bursts, frequency-hopping signals, drifting carriers and intermittent
interference visible at a glance. Because it keeps a history, weak signals that would be lost in
the noise of a single spectrum stand out as persistent traces.

.. note::

   **Claude Code** This is an exercise using claude code + a predefined AI skill 
   to connect and capture data. Make sure you have access to claude enterprise

**AI skills** are packaged instructions that teach an AI assistant how to carry out a particular kind
of task. A skill is typically a Markdown file, sometimes with supporting scripts, that describes a
workflow step by step: what to do, in what order, what to check and what a good result looks like.
The assistant loads a skill only when the task calls for it, so it gains specialised know-how without
that knowledge having to be built into the model.

**MCP servers** give an AI assistant the ability to act on external systems. MCP (Model Context Protocol)
is an open standard through which a server exposes a set of tools, such as "connect to a device",
"set a property" or "capture data", that the assistant can call in a uniform way. The server handles the actual
communication with the hardware, database or service. The pyadi-iio MCP server, for instance, lets
the assistant control ADI hardware over IIO.

.. note::

   **Skill** On the available RaspberryPi5 images you have the skill already built in
   claude and the mcp server necessary already installed. You can already use the skill.

To run the skill open claude code from the terminal.

.. figure:: ../images/analysis_control_eval/terminal_kuiper.png
   :align: center
   :width: 40em

   Terminal icon in the Kuiper Linux taskbar

.. code-block:: bash

   claude

It will probably prompt you to login, otherwise just type /login. The login window will
open the browser for you and you can type you credentials there. AFter login, the terminal
should look like:

.. figure:: ../images/analysis_control_eval/claude_after_login.png
   :align: center
   :width: 30em

   Claude Code in the terminal after login



In claude, type:

.. code-block:: bash

   /capture-data-pluto

.. figure:: ../images/analysis_control_eval/claude_capture_pluto.png
   :alt: Running the capture-data-pluto skill in Claude Code
   :align: center
   :width: 40em

   Running the capture-data-pluto skill in Claude Code

It is expected to run for about ~1 minute.

It should start going through all the steps in the skill to connect to pluto, 
configure it and to create a graphical interface using pyQt in order to display the
FFT plot and the waterfall pluto. It should also add some controls both for the pluto
(gain control, tx attenuation, LO frequency) and for the view of the waterfall itself
(color scheme, dbFS to color range, contrast, a clear button).

.. figure:: ../images/analysis_control_eval/pluto_waterfall_window.png
   :alt: Pluto FFT and waterfall window
   :align: center
   :width: 40em

   FFT and waterfall window with the Pluto and display controls

4. Decoding Analog video
~~~~~~~~~~~~~~~~~~~~~~~~

.. important::

   This exercise also features a SKILL.md for claude, and uses a frequency of 5782MHz, which
   is not readily available on Pluto. Fortunately, there are firmware configurations that can
   be applied to pluto to "hack" it:

   **Prerequisites:**

   * **Pluto hack**: `Customizing Pluto <https://analogdevicesinc.github.io/system-level/tools/pluto/users/customizing/#configuration-via-u-boot>`__
   * **Pluto firmware update**: `Firmware Update Guide <https://wiki.analog.com/university/tools/pluto/users/firmware>`__

.. important::

   A receiver antenna must be connected to the **RX** antenna connector of the Pluto
   before running this exercise — the video signal is received over the air, so without
   an antenna nothing will be detected or decoded.

   .. figure:: ../images/hw_setup/pluto_qpsk_setup.jpg
      :align: center
      :width: 20em

      Pluto setup with the antenna connected to the RX connector

This exercise targets a Drone with a camera, which we provide at the workshop, broadcasting
the video signal at 5732.1 MHz. Claude was used to create a draft of an application that
sweeps the spectrum and classifies transmissions, and decodes video input. The information from these runs were bundled into a skill
that can easily be applied to any other agent with no previous context and it could create a new one
from scratch. The video standard is NTSC.

This is useful because the information from this skill could be then tweaked for different systems
or other end uses.

The steps for running this skill are similar with the ones in the previous exercise. Open
claude (or use the already opened instance) and type:

.. code-block:: bash

   /FPVideoDetSkill

.. figure:: ../images/analysis_control_eval/claude_run_video_skill.png
   :align: center
   :width: 30em

   Running the FPVideoDetSkill skill in Claude Code

This is expected to run for approximatively ~10 minutes.

When the skill finishes running it will provide a complete application with a graphical
user interface, with live video streaming from the drone camera. The final application,
when run will look something like:

.. figure:: ../images/analysis_control_eval/video_skill_output.png
   :align: center
   :width: 40em

   FPV video scanner application showing the decoded drone video, detections and sweep spectrum

5. Binary Phase Shift Keying (BPSK)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Binary Phase Shift Keying is the simplest type of Phase Modulation where the binary data (bits 0 and 1)
are encoded using two distinct phase states of the carrier.

**How the Python Script is Structured**

.. figure:: images/exercises/pluto_exercises/bpsk_loopback/tx_rx_flow_diagram.png
   :align: center
   :width: 45em

   BPSK transmitter and receiver signal processing chain

**Transmitter:**

#. Configure SDR
#. Create array of bits
#. Differential Encoding
#. Interpolate with 16 sps and Remap symbols: bit 0 → -1, bit 1 → 1
#. Shift Spectrum
#. Call tx() function and transmit

**Receiver:**

#. Call rx() function to receive data
#. Adjust the frequency offset (coarse)
#. Select the right samples and decimate (Symbol Sync)
#. Fine frequency and phase adjustment (Costas Loop)
#. Differential Decoding
#. Plot data

Using PyADI-IIO (Pluto, Jupiter, Talise)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**Pluto**

The Python script performs the following steps:

**Transmitter - Create bits and encode:**

.. code-block:: python
   :linenos:

   # Create the array of bits and encode them with Differential Encoding
   num_symbols = 1000
   bits = np.random.randint(0, 2, num_symbols)

   # Differential encoding
   encoded_bits = np.zeros(num_symbols, dtype=int)
   encoded_bits[0] = bits[0]
   for i in range(1, num_symbols):
       encoded_bits[i] = encoded_bits[i-1] ^ bits[i]

**Transmitter - Interpolate and shift spectrum:**

.. code-block:: python
   :linenos:
   :lineno-start: 12

   # Repeat each bit 16 times (interpolate) => 16sps
   sps = 16
   samples = np.repeat(encoded_bits * 2 - 1, sps).astype(np.complex64)

   # For BPSK the data is complex (Q = 0)
   # Shift spectrum to a higher frequency
   f_offset = 100000  # 100 kHz offset
   t = np.arange(len(samples)) / sample_rate
   samples = samples * np.exp(2.0j * np.pi * f_offset * t)

   # Transmit
   sdr.tx(samples)

**Receiver - Coarse frequency adjustment:**

.. code-block:: python
   :linenos:
   :lineno-start: 25

   # Receive samples
   rx_samples = sdr.rx()

   # Square the signal to find frequency offset
   squared = rx_samples ** 2
   fft_squared = np.fft.fftshift(np.fft.fft(squared))
   freqs = np.fft.fftshift(np.fft.fftfreq(len(squared), 1/sample_rate))
   max_freq = freqs[np.argmax(np.abs(fft_squared))]
   offset_freq = max_freq / 2  # Divide by 2 because we squared

   # Apply frequency correction
   t = np.arange(len(rx_samples)) / sample_rate
   rx_corrected = rx_samples * np.exp(-2.0j * np.pi * offset_freq * t)

Follow these steps to run the BPSK transmission and reception experiment:

#. Make the loopback setup using Pluto with TX connected to RX via an SMA cable and connect it to your PC.

   .. figure:: ../images/hw_setup/pluto_loopback_setup.jpg
      :align: center
      :width: 20em

      Pluto SDR with loopback cable connecting TX to RX

#. Go to ``~/Desktop/exercises/5-binary-phase-shift-keying-bpsk/python`` and open **bpsk_loopback_pluto.py**
   using **Visual Studio Code IDE**.

#. Run the script from the terminal with ``python3 bpsk_loopback_pluto.py``. Stop it by closing the window.

#. A series of plots appear showing the BPSK signal processing stages:

   .. figure:: images/exercises/pluto_exercises/bpsk_loopback/bpsk_bits_transmitted.png
      :alt: BPSK Bits Transmitted
      :align: center
      :width: 40em

      Bits transmitted - original binary data.

   .. figure:: images/exercises/pluto_exercises/bpsk_loopback/bpsk_samples_transmitted.png
      :alt: BPSK Samples Transmitted
      :align: center
      :width: 40em

      Samples transmitted - 16 samples per symbol.

   .. figure:: images/exercises/pluto_exercises/bpsk_loopback/bpsk_tx_constellation_plot.png
      :alt: BPSK TX Constellation
      :align: center
      :width: 40em

      TX constellation - two points at -1 and +1.

   .. figure:: images/exercises/pluto_exercises/bpsk_loopback/bpsk_samples_received_raw.png
      :alt: BPSK Samples Received Raw
      :align: center
      :width: 40em

      Samples received raw - before any correction.

   .. figure:: images/exercises/pluto_exercises/bpsk_loopback/bpsk_rx_constellation_plot.png
      :alt: BPSK RX Constellation Raw
      :align: center
      :width: 40em

      RX constellation raw - scattered due to frequency and phase offset.

   .. figure:: images/exercises/pluto_exercises/bpsk_loopback/bpsk_coarse_freq_adj_samples.png
      :alt: BPSK Coarse Frequency Adjustment
      :align: center
      :width: 40em

      Samples after coarse frequency adjustment.

   .. figure:: images/exercises/pluto_exercises/bpsk_loopback/bpsk_rx_coarse_freq_constellation_plot.png
      :alt: BPSK RX Constellation After Coarse Freq
      :align: center
      :width: 40em

      RX constellation after coarse frequency correction - phase offset remains.

   .. figure:: images/exercises/pluto_exercises/bpsk_loopback/bspk_right_sample_selection.png
      :alt: BPSK Right Sample Selection
      :align: center
      :width: 40em

      Samples after timing recovery - selecting 1 of each 16 samples.

   .. figure:: images/exercises/pluto_exercises/bpsk_loopback/bpsk_rx_right_sample_constellation_plot.png
      :alt: BPSK RX Constellation Right Samples
      :align: center
      :width: 40em

      RX constellation after timing recovery - mid-constellation points eliminated.

   .. figure:: images/exercises/pluto_exercises/bpsk_loopback/bpsk_costas_loop_sample.png
      :alt: BPSK Costas Loop Samples
      :align: center
      :width: 40em

      Samples after Costas loop - fine frequency and phase correction applied.

   .. figure:: images/exercises/pluto_exercises/bpsk_loopback/bspk_rx_costas_loop_constellation_plot.png
      :alt: BPSK RX Constellation After Costas Loop
      :align: center
      :width: 40em

      RX constellation after Costas loop - clean clusters at -1 and +1.


.. collapsible:: Jupiter

   This exercise demonstrates BPSK modulation and demodulation using Jupiter SDR with Python.

   Follow these steps:

   #. Make the hardware setup using Jupiter SDR with TX1A connected to RX1A via loopback cable.

      .. figure:: ../images/hw_setup/jupiter_psk_setup.png
         :alt: Jupiter SDR PSK Setup
         :align: center
         :width: 40em

         Jupiter SDR setup with TX1A connected to RX1A via loopback cable

   #. From the ``~/Desktop/exercises/5-binary-phase-shift-keying-bpsk/python`` folder, open **bpsk_loopback_jupiter.py**
      using **Visual Studio Code IDE**.

   #. Observe in the script that the configuration uses ``adi.adrv9002`` for Jupiter:

      .. code-block:: python
         :linenos:
         :lineno-start: 1
         :class: code-spaced

         import adi
         import numpy as np

         # Configure properties
         sdr = adi.adrv9002(uri="ip:jupiter.local")  # Create Radio

         center_freq = 915000000  # Hz
         sample_rate = 30720000  # TX sample rate

         sdr.rx_ensm_mode_chan0 = "rf_enabled"
         sdr.tx_hardwaregain_chan0 = -20
         sdr.rx_hardwaregain_chan0 = 0
         sdr.tx_ensm_mode_chan0 = "rf_enabled"
         sdr.tx_cyclic_buffer = True
         sdr.tx_buffer_size = 1024
         sdr.rx_buffer_size = 32768
         sdr.tx0_lo = center_freq
         sdr.rx0_lo = center_freq

         fs = int(sdr.rx0_sample_rate)

   #. Run the script from the terminal with ``python3 bpsk_loopback_jupiter.py``.

   #. Observe the output plots showing the BPSK signal processing stages.

      .. figure:: images/exercises/jupiter_exercises/bpsk_loopback/transmitted_data_encoded.png
         :alt: BPSK Transmitted Data Encoded
         :align: center
         :width: 40em

         Differentially encoded bits ready for transmission

      .. figure:: images/exercises/jupiter_exercises/bpsk_loopback/tx_samples_wo_freq_shift.png
         :alt: BPSK TX Samples Without Frequency Shift
         :align: center
         :width: 40em

         TX samples before frequency shift - symbols at -1 and +1

      .. figure:: images/exercises/jupiter_exercises/bpsk_loopback/tx_samples_with_freq_shift.png
         :alt: BPSK TX Samples With Frequency Shift
         :align: center
         :width: 40em

         TX samples after frequency shift - complex sinusoid modulation

      .. figure:: images/exercises/jupiter_exercises/bpsk_loopback/rx_samples_wo_freq_shift.png
         :alt: BPSK RX Samples Without Frequency Adjustment
         :align: center
         :width: 40em

         RX samples before any correction

      .. figure:: images/exercises/jupiter_exercises/bpsk_loopback/rx_constellation_with_freq_shift.png
         :alt: BPSK RX Constellation With Frequency Offset
         :align: center
         :width: 40em

         RX constellation showing frequency and phase offset

      .. figure:: images/exercises/jupiter_exercises/bpsk_loopback/rx_samples_with_freq_adj.png
         :alt: BPSK RX Samples With Frequency Adjustment
         :align: center
         :width: 40em

         RX samples after coarse frequency correction

      .. figure:: images/exercises/jupiter_exercises/bpsk_loopback/rx_constellation_with_symbol_sync.png
         :alt: BPSK RX Constellation With Symbol Sync
         :align: center
         :width: 40em

         RX constellation after timing recovery - selecting optimal sample points

      .. figure:: images/exercises/jupiter_exercises/bpsk_loopback/rx_samples_with_costas_loop.png
         :alt: BPSK RX Samples With Costas Loop
         :align: center
         :width: 40em

         RX samples after Costas loop - fine frequency and phase correction

      .. figure:: images/exercises/jupiter_exercises/bpsk_loopback/rx_constellation_with_costas_loop.png
         :alt: BPSK RX Constellation After Costas Loop
         :align: center
         :width: 40em

         RX constellation after Costas loop - clean clusters at -1 and +1

      .. figure:: images/exercises/jupiter_exercises/bpsk_loopback/rx_tx_samples_decoded.png
         :alt: BPSK TX RX Decoded Samples
         :align: center
         :width: 40em

         Comparison of transmitted and received decoded bits

   #. Close all plot windows to stop.


.. collapsible:: Talise

   Follow these steps:

   #. From the ``~/Desktop/exercises/5-binary-phase-shift-keying-bpsk/python`` folder, open **bpsk_pluto_loopback_talise_zu11eg.py**
      using **Visual Studio Code IDE**.

   #. Observe the "Configure SDR" section for Talise:

      .. code-block:: python
         :linenos:
         :lineno-start: 1
         :class: code-spaced

         # Configure properties
         sdr = adi.adrv9009_zu11eg("ip:10.48.65.182")  # Create Radio
         sdr.rx_enabled_channels = [0]
         sdr.tx_enabled_channels = [0]
         sdr.tx_cyclic_buffer = True
         sdr.tx_cyclic_buffer = True
         sdr.gain_control_mode_chan0 = "slow_attack"
         sdr.gain_control_mode_chan1 = "slow_attack"
         sdr.tx_hardwaregain_chan0 = -20
         sdr.tx_hardwaregain_chan1 = -20
         sdr.tx_hardwaregain_chan1_chip_b = -80
         sdr.tx_hardwaregain_chan1_chip_b = -80
         sdr.gain_control_mode_chan0 = "slow_attack"
         sdr.gain_control_mode_chan1 = "slow_attack"
         sdr.gain_control_mode_chan0_chip_b = "slow_attack"
         sdr.gain_control_mode_chan1_chip_b = "slow_attack"
         sdr.rx_buffer_size = 32768
         sdr.tx_buffer_size = 1024

         fs = int(sdr.rx_sample_rate)

   #. Insert the IP address on line 2 to remotely connect to Talise:

      .. code-block:: python
         :linenos:
         :lineno-start: 2
         :class: code-spaced

         sdr = adi.adrv9009_zu11eg("ip:10.48.65.182")  # Create Radio object for Talise

   #. Run the script from the terminal with ``python3 bpsk_pluto_loopback_talise_zu11eg.py``. Stop it by closing the window.


Raw Loopback in GNU Radio - No Additional DSP (Pluto, Jupiter)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This GNU Radio exercise is the BPSK equivalent of the QPSK raw loopback: it intentionally
omits matched filter, frequency correction, and timing recovery to show what happens without
them. Compare the result with the fully processed BPSK Python loopback above to see why each
DSP stage matters.

**Transmitter:**

* Generate a sequence of bits
* Map bits onto BPSK symbols (-1, +1)
* Offset the spectrum to the right to avoid DC leakage

**Receiver:**

* Shift the spectrum back to DC
* Display time, frequency, and constellation plots — with no additional processing

**Pluto**

Follow these steps:

#. Make the loopback setup using Pluto with TX connected to RX via an SMA cable and connect it to your PC.

   .. figure:: ../images/hw_setup/pluto_loopback_setup.jpg
      :align: center
      :width: 20em

      Pluto SDR with loopback cable connecting TX to RX

#. Open the terminal and launch GNU Radio Companion:

   .. shell::
      :user: analog
      :group: analog
      :show-user:

      $ gnuradio-companion

#. In GNU Radio Companion, open **BPSK_raw_loopback_pluto.grc** from
   ``~/Desktop/exercises/5-binary-phase-shift-keying-bpsk/gnu-radio``.

#. Click the **Execute** button (green arrow) to run the flowgraph.

#. Observe the output displays:

   **Observations:**

   * No frequency offset because the example works on loopback and the LO is the same for RX and TX
   * But has a phase offset between the two paths
   * The constellation shows two clusters that may be rotated away from the real axis
   * Try tweaking the frequency offset slider between TX and RX and see how the data looks — this
     happens when transmitting and receiving between two different devices
   * The spectrum is inefficiently used (spectrum of square wave, no pulse shaping)

#. Click the **Stop** button (red square) when finished.

.. collapsible:: Jupiter

   Follow these steps:

   #. Make the loopback setup with Jupiter — connect TX to RX and connect the board via Ethernet.

      .. figure:: ../images/hw_setup/jupiter_loopback_setup.png
         :align: center
         :width: 20em

         Jupiter SDR with loopback cable connecting TX to RX

   #. Open the terminal and launch GNU Radio Companion:

      .. shell::
         :user: analog
         :group: analog
         :show-user:

         $ gnuradio-companion

   #. In GNU Radio Companion, open **BPSK_raw_loopback_jupiter.grc** from
      ``~/Desktop/exercises/5-binary-phase-shift-keying-bpsk/gnu-radio``.

   #. Click the **Execute** button (green arrow) to run the flowgraph.

   #. Observe the same effects as the Pluto version. The frequency offset slider
      demonstrates what happens when TX and RX oscillators are not perfectly synchronized.

   #. Click the **Stop** button (red square) when finished.


.. _sdr-qpsk:

6. Quadrature Phase Shift Keying (QPSK)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

QPSK is similar to BPSK but has more symbols. It encodes 2 bits per symbol using four
constellation points at 45°, 135°, 225°, and 315°. This doubles spectral efficiency compared to BPSK.

**QPSK GNU Radio Loopback Structure**

The QPSK loopback example in GNU Radio demonstrates the full DSP chain:

.. figure:: images/exercises/pluto_exercises/qpsk_gnuradio/qpsk_loopback_gnuradio_example.png
   :align: center
   :width: 45em

   QPSK loopback GNU Radio flowgraph with TX and RX chains

**Transmitter:**

* Constellation Modulator block: maps bytes into symbols and applies RRC filter

**Receiver:**

* **Frequency Locked Loop (FLL)**: Dynamically adjusts the frequency of the received spectrum
* **Symbol Sync**: Applies RRC filter and selects the right 1 out of 16 symbols
* **Differential Decoder**: Decodes the differentially encoded symbols
* **Constellation Receiver (Costas Loop)**: Fine tunes the remaining frequency and phase error

.. figure:: images/exercises/pluto_exercises/qpsk_simple/qpsk_loopback_gnuradio_run_results.png
   :align: center
   :width: 45em

   QPSK loopback results: same pattern of symbols at TX and demodulated RX

**Key observations:**

* The green trace shows the RX spectrum after FLL block (centered around DC)
* The eye diagram after Costas loop shows clean transitions
* Using the rotation slider, you can rotate the constellation in steps of 90° and observe
  that the symbols received are the same due to Differential Decoding

Raw Loopback - No Additional DSP (Pluto, Jupiter)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Intentionally omits matched filter, frequency correction, and timing recovery to show what happens
without them: wide spectrum, rotating constellation, wrong samples.

.. figure:: images/exercises/pluto_exercises/qpsk_gnuradio/qpsk_gnuradio_flowgraph.png
   :align: center
   :width: 45em

   QPSK flowgraph without additional DSP processing

**Transmitter:**

* Generate sequence of bits
* Map bits onto symbols
* Offset spectrum to the right to not overlap with DC leakage

**Receiver:**

* Shift the spectrum back to DC

**Pluto**

Follow these steps:

#. Make the loopback setup using Pluto with TX connected to RX via an SMA cable and connect it to your PC.

   .. figure:: ../images/hw_setup/pluto_loopback_setup.jpg
      :align: center
      :width: 20em

      Pluto SDR with loopback cable connecting TX to RX

#. Open the terminal and launch GNU Radio Companion:

   .. shell::
      :user: analog
      :group: analog
      :show-user:

      $ gnuradio-companion

#. In GNU Radio Companion, open **QPSK_raw_loopback_pluto.grc** from
   ``~/Desktop/exercises/6-quadrature-phase-shift-keying-qpsk``.

#. Click the **Execute** button (green arrow) to run the flowgraph.

#. Observe the output displays:

   .. figure:: images/exercises/pluto_exercises/qpsk_gnuradio/qpsk_no_processing_result1.png
      :align: center
      :width: 45em

      QPSK without DSP: no frequency offset because loopback uses same LO, but has phase offset

   .. figure:: images/exercises/pluto_exercises/qpsk_gnuradio/qpsk_no_processing_result2.png
      :align: center
      :width: 45em

      The spectrum is inefficiently used (spectrum of square wave)

   **Observations:**

   * No frequency offset because the example works on loopback and the LO is the same for RX and TX
   * But has a phase offset between the two paths
   * Try tweaking the frequency offset between TX and RX and see how the data looks - this happens
     when transmitting and receiving between two different devices
   * The spectrum is inefficiently used (spectrum of square wave)

#. Click the **Stop** button (red square) when finished.

.. collapsible:: Jupiter

   Follow these steps:

   #. Make the loopback setup with Jupiter — connect TX to RX and connect the board via Ethernet.

      .. figure:: ../images/hw_setup/jupiter_loopback_setup.png
         :align: center
         :width: 20em

         Jupiter SDR with loopback cable connecting TX to RX

   #. Open the terminal and launch GNU Radio Companion:

      .. shell::
         :user: analog
         :group: analog
         :show-user:

         $ gnuradio-companion

   #. In GNU Radio Companion, open **QPSK_raw_loopback_jupiter.grc** from
      ``~/Desktop/exercises/6-quadrature-phase-shift-keying-qpsk``.

   #. Click the **Execute** button (green arrow) to run the flowgraph.

   #. Observe the same effects as the Pluto version. The frequency offset slider
      demonstrates what happens when TX and RX oscillators are not perfectly synchronized.

   #. Click the **Stop** button (red square) when finished.

**Conclusions:**

* The frequency offset and LO drift is required to be corrected at receiver
* The phase offset of the LO at the receiver is required to be corrected
* These are varying with distance and temperature in time → need feedback loop to constantly adjust
* The correct sample from the received signal needs to be extracted (not transitions)
* Even if we do all these, if we rotate the constellation 180°, the symbols received will be out of place


Text File Messaging (Pluto, Jupiter)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. note::

   **Bonus exercise.** This is an optional bonus exercise — feel free to pick and
   choose which bonus exercises you try.

This exercise extends the :ref:`Console Messaging <qpsk-console-messaging>` concept: instead of displaying messages on the console,
the transmitter reads a text file and sends its contents over the air using QPSK, and the receiver
writes the decoded text to a file (``received.txt``). The same packet-based structure is used —
access key, payload length, data, and CRC32 — but the data source and sink are files on disk.

Like Console Messaging, this is a point-to-point exercise: the transmitter flowgraph runs on a
separate device (typically set up by the instructor). The steps below open only the receiver
flowgraph. If you want to run both sides yourself, the transmitter flowgraphs are in the
``transmitter_pluto`` / ``transmitter_jupiter`` subfolders alongside the receiver.

.. figure:: images/exercises/pluto_exercises/qpsk_txtfile_messaging/text_file_msg_gnuradio_schematic.png
   :alt: QPSK Text File Messaging Flowgraph
   :align: center
   :width: 45em

   Transmitter reads from a text file; receiver writes decoded data to ``received.txt``

**Pluto**

Follow these steps:

#. Make the following setup: connect the receiver antenna to the RX antenna connector and the
   transmitter antenna to the TX antenna connector. Then connect the Pluto to your PC.

   .. figure:: ../images/hw_setup/pluto_qpsk_setup.jpg
      :alt: QPSK Pluto Setup
      :align: center
      :width: 40em

      QPSK Pluto Setup - receiver antenna connected to RX connector

#. Open the terminal and navigate to the exercises directory, then launch GNU Radio Companion:

   .. shell::
      :user: analog
      :group: analog
      :show-user:

      $ cd ~/Desktop/exercises
      $ gnuradio-companion

#. In GNU Radio Companion, open **qpsk_receiver_txtfile_pluto.grc** from
   ``~/Desktop/exercises/6-quadrature-phase-shift-keying-qpsk/text-file-messaging/pluto/receiver_pluto``.

#. Click the **Execute** button (green arrow) to run the flowgraph.

#. Observe the output — the received text is written to ``received.txt`` in the same
   directory as the flowgraph:

   .. figure:: images/exercises/pluto_exercises/qpsk_txtfile_messaging/text_file_msg_gnuradio_output.png
      :alt: QPSK Text File Messaging Output
      :align: center
      :width: 40em

      Received text file contents and signal quality plots

#. Click the **Stop** button (red square) when finished. Open ``received.txt`` to verify the
   decoded message.

.. collapsible:: Jupiter

   Follow these steps:

   #. Make the following setup: connect the receiver antenna to the RX antenna connector and the
      transmitter antenna to the TX antenna connector.

      .. figure:: ../images/hw_setup/jupiter_psk_setup.png
         :alt: Jupiter SDR Hardware Setup for Text File Messaging
         :align: center
         :width: 40em

         Jupiter SDR setup - receiver antenna connected to RX connector

   #. Open the terminal and launch GNU Radio Companion:

      .. shell::
         :user: analog
         :group: analog
         :show-user:

         $ cd ~/Desktop/exercises
         $ gnuradio-companion

   #. In GNU Radio Companion, open **qpsk_receiver_txtfile_jupiter.grc** from
      ``~/Desktop/exercises/6-quadrature-phase-shift-keying-qpsk/text-file-messaging/jupiter/receiver_jupiter``.

   #. Click the **Execute** button (green arrow) to run the flowgraph.

   #. Observe the received text written to ``received.txt``, along with the constellation
      diagram showing the QPSK signal quality.

   #. Click the **Stop** button (red square) when finished.


7. Amplitude Shift Keying (ASK) in GNU Radio (Pluto, Jupiter)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

ASK encodes data by varying signal amplitude. This exercise uses 4-ASK with symbol levels
between (0, 1/3, 2/3, 1).

.. figure:: images/exercises/pluto_exercises/ask_loopback/ask_gnuradio_example.png
   :align: center
   :width: 45em

   ASK GNU Radio flowgraph showing transmitter and receiver

**Transmitter:**

* Generate four symbols repeatedly
* Repeat each symbol 100 times (100 sps)
* Offset frequency with a complex sinusoid

**Receiver:**

* Decimate (keep only 1 in 100 samples)
* Compute the magnitude of the RX signal

**Pluto**

Follow these steps:

#. Make the loopback setup using Pluto with TX connected to RX via an SMA cable and connect it to your PC.

   .. figure:: ../images/hw_setup/pluto_loopback_setup.jpg
      :align: center
      :width: 20em

      Pluto SDR with loopback cable connecting TX to RX

#. Open the terminal by pressing **Ctrl + Alt + T** and launch GNU Radio Companion:

   .. shell::
      :user: analog
      :group: analog
      :show-user:

      $ gnuradio-companion

#. In GNU Radio Companion, open **ASK_loopback_pluto.grc** from
   ``~/Desktop/exercises/7-amplitude-shift-keying-ask``.

#. Click the **Execute** button (green arrow) to run the flowgraph.

#. Observe the output displays:

   .. figure:: images/exercises/pluto_exercises/ask_loopback/ask_gnuradio_example_result.png
      :align: center
      :width: 45em

      ASK output showing TX symbols, RX constellation with 4 amplitude levels, and magnitude plots

   * **TX symbols**: 100 sps for each symbol between (0, 1/3, 2/3, 1)
   * **RX constellation**: 4 levels of amplitude on the real axis
   * **RX unprocessed signal**: Raw received I/Q samples
   * **Magnitude of RX signal (decimated)**: Only the magnitude, after keeping 1 in 100 samples

#. Use the frequency offset slider to offset the TX signal relative to TX LO frequency
   and observe the changes in the spectrum display.

#. Click the **Stop** button (red square) when finished.


.. collapsible:: Jupiter

   Follow these steps:

   #. Make the hardware setup using Jupiter SDR with TX1A connected to RX1A via loopback cable.

      .. figure:: ../images/hw_setup/jupiter_loopback_setup.png
         :alt: Jupiter SDR Hardware Setup for ASK
         :align: center
         :width: 40em

         Jupiter SDR setup with TX1A connected to RX1A via loopback cable

   #. Open the terminal and launch GNU Radio Companion:

      .. shell::
         :user: analog
         :group: analog
         :show-user:

         $ cd ~/Desktop/exercises
         $ gnuradio-companion

   #. In GNU Radio Companion, open **ASK_loopback_jupiter.grc** from
      ``~/Desktop/exercises/7-amplitude-shift-keying-ask``.

   #. Click the **Execute** button (green arrow) to run the flowgraph.

   #. Observe the output displays:

      * **Transmitted Samples**: Shows the repeated symbols with 100 samples per symbol
      * **Received Samples (Unprocessed)**: Raw I/Q signal from the receiver showing amplitude variations
      * **Received Spectrum**: Frequency-domain representation showing the offset carrier
      * **Received Constellation**: Shows **4 distinct amplitude levels** on the real axis (0, 1/3, 2/3, 1)
      * **Magnitude RX**: Time-domain plot showing only the amplitude of the received signal
      * **Decimated RX**: After keeping 1 in 100 samples, showing the recovered symbol sequence

   #. You can adjust the frequency offset slider to observe how the received signal changes in the spectrum display.

   #. Click the **Stop** button (red square) when finished.


8. Digital QAM Modulation (Pluto)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This DataX exercise explores **16-QAM (Quadrature Amplitude Modulation)**, a higher-order
modulation scheme that encodes 4 bits per symbol by varying both phase and amplitude.
Unlike BPSK (1 bit/symbol) or QPSK (2 bits/symbol), 16QAM uses 16 distinct constellation points,
achieving higher spectral efficiency at the cost of requiring better signal quality.

**GNU Radio Implementation:**

.. important::

   The GNU Radio **Differential Encoder/Decoder blocks do NOT support 16QAM**.
   You must manually rotate the constellation after demodulation to align it with the
   transmitted pattern. Use the slider to find the correct rotation of the constellation.

.. figure:: images/exercises/16qam_with_evm/psk_modulation_gnuradio_schematic.png
   :align: center
   :width: 45em

   16QAM Loopback flowgraph with EVM measurements - Transmitter and Receiver chains

**Setup:**

#. Connect the loopback cable between TX1 and RX1:

   .. figure:: ../images/hw_setup/pluto_loopback_setup.jpg
      :align: center
      :width: 45em

      Pluto SDR with loopback cable connecting TX to RX

#. Open GNU Radio Companion:

   .. shell::
      :user: analog
      :group: analog
      :show-user:

      $ gnuradio-companion

#. Load the 16QAM flowgraph:

   * Click **File** → **Open**
   * Navigate to: ``~/Desktop/exercises/8-digital-qam-modulation``
   * Open: ``16QAM_loopback_pluto.grc``

**What You'll See Before Running:**

The flowgraph contains:

* **Transmitter chain**:

  * Random source → 16QAM modulator → Root Raised Cosine (RRC) filter → PlutoSDR Sink

* **Receiver chain**:

  * PlutoSDR Source → RRC filter → 16QAM demodulator → Constellation sink

* **EVM measurement blocks**:

  * Custom Python blocks that calculate Min, Max, and RMS EVM on 100-symbol windows

**Steps:**

#. Run the flowgraph by clicking the **Run** button (green arrow) in the toolbar.

#. Observe the output displays:

   .. figure:: images/exercises/16qam_with_evm/psk_modulation_gnuradio_plot1.png
      :align: center
      :width: 45em

      Same pattern of symbols at TX and demodulated RX. Green shows RX Spectrum after FLL block.

   .. figure:: images/exercises/16qam_with_evm/psk_modulation_gnuradio_plot2.png
      :align: center
      :width: 45em

      Eye diagram after Costas loop of the RX. Use the slider to manually rotate the constellation
      in steps of 90° until it aligns with the transmitted pattern (differential decoding is not
      available for 16QAM).

#. **Observe EVM measurements:**

   .. figure:: images/exercises/16qam_with_evm/psk_modulation_gnuradio_evm_measurement.png
      :align: center
      :width: 45em

      EVM measurements: Instantaneous EVM (%) for each received symbol, Min/Max/RMS EVM over 100 symbols

   The EVM display shows:

   * **Instantaneous EVM (%)**: EVM for each received symbol
   * **Min EVM (%)**: Minimum EVM in 100 symbols
   * **RMS EVM (%)**: Root-mean-square EVM for 100 symbols
   * **Max EVM (%)**: Maximum EVM for 100 symbols
   * **Average EVM (%)**: Running average

#. **Understanding the Python blocks:**

   .. figure:: images/exercises/16qam_with_evm/psk_modulation_python_blocks.png
      :align: center
      :width: 45em

      Python blocks for EVM calculation - EVM RMS is computed over 100-sample windows

   EVM RMS is the RMS value for one window (100 samples) of instantaneous EVM points
   calculated by the EVM Measurement block.

#. Click the **Stop** button (red square) when finished.


9. QPSK Synchronization (Constellation Modulator, FLL, Symbol Sync, Costas Loop)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

These exercises build on the QPSK fundamentals covered in the
:ref:`QPSK exercises <sdr-qpsk>`.
Before starting these exercises, complete the following QPSK exercises:

* **QPSK GNU Radio Loopback Structure** - Understanding the full DSP chain
* **Console Messaging** - Packet-based transmission
* **QPSK Without Additional DSP** - Raw QPSK loopback

The following exercises add the receiver DSP blocks one at a time: the Constellation
Modulator (RRC pulse shaping), the Frequency Locked Loop (coarse frequency correction),
and then the Symbol Sync and Costas Loop blocks, each isolated and explained in detail.

Constellation Modulator (Pluto)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Uses Root-Raised Cosine (RRC) filters for pulse shaping, giving a cleaner spectrum than raw QPSK.

.. figure:: images/exercises/pluto_exercises/qpsk_gnuradio_const_modulator/qpsk_modulator_gnuradio_schematic.png
   :align: center
   :width: 45em

   QPSK flowgraph with Constellation Modulator and RRC filter

**Constellation Modulator block:** Maps bytes into symbols and applies RRC filter.

**RRC filter at RX:** Completes the matched filter pair.

Follow these steps:

#. Make the loopback setup using Pluto with TX connected to RX via an SMA cable and connect it to your PC.

   .. figure:: ../images/hw_setup/pluto_loopback_setup.jpg
      :align: center
      :width: 20em

      Pluto SDR with loopback cable connecting TX to RX

#. Open the terminal and launch GNU Radio Companion:

   .. shell::
      :user: analog
      :group: analog
      :show-user:

      $ gnuradio-companion

#. In GNU Radio Companion, open **constellation_modulator_loopback_pluto.grc** from
   ``~/Desktop/exercises/9-quadrature-phase-shift-keying-qpsk/constellation-modulator``.

#. Click the **Execute** button (green arrow) to run the flowgraph.

#. Observe the output displays:

   .. figure:: images/exercises/pluto_exercises/qpsk_gnuradio_const_modulator/qpsk_modulator_gnuradio_result_optimized_bw.png
      :align: center
      :width: 45em

      The bandwidth is optimized due to matched filters (one from Const. Modulator at TX and one at RX)

   .. figure:: images/exercises/pluto_exercises/qpsk_gnuradio_const_modulator/qpsk_modulator_gnuradio_result_undecimated_rx.png
      :align: center
      :width: 45em

      The RX signal is not decimated by selecting the right samples

#. Click the **Stop** button (red square) when finished.

**Conclusion:** Using the Constellation Modulator block, the transmitted bits are mapped into IQ
symbols and a RRC filter is applied on the Transmitter path, thus the bandwidth used is optimized.


Frequency Locked Loop - FLL (Pluto)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Adds a Frequency Locked Loop (FLL) to automatically correct for oscillator differences between
TX and RX, keeping the spectrum centered.

.. figure:: images/exercises/pluto_exercises/qpsk_fll/qpsk_fll_gnuradio_schematic.png
   :align: center
   :width: 45em

   QPSK flowgraph with FLL block that dynamically adjusts the frequency of the received spectrum

Follow these steps:

#. Make the loopback setup using Pluto with TX connected to RX via an SMA cable and connect it to your PC.

   .. figure:: ../images/hw_setup/pluto_loopback_setup.jpg
      :align: center
      :width: 20em

      Pluto SDR with loopback cable connecting TX to RX

#. Open the terminal and launch GNU Radio Companion:

   .. shell::
      :user: analog
      :group: analog
      :show-user:

      $ gnuradio-companion

#. In GNU Radio Companion, open **FLL_loopback_pluto.grc** from
   ``~/Desktop/exercises/9-quadrature-phase-shift-keying-qpsk/frequency-locked-loop-fll``.

#. Click the **Execute** button (green arrow) to run the flowgraph.

#. Use the slider to tweak the frequency offset between TX and RX. Observe how the spectrum after FLL
   block stays centered around DC.

   .. figure:: images/exercises/pluto_exercises/qpsk_fll/qpsk_fll_result1.png
      :align: center
      :width: 45em

      Use the slider to tweak the frequency offset - observe spectrum after FLL stays centered around DC

   .. figure:: images/exercises/pluto_exercises/qpsk_fll/qpsk_fll_result2.png
      :align: center
      :width: 40em

      A more precise frequency offset correction still needs to be applied

#. Click the **Stop** button (red square) when finished.


Symbol Sync (Pluto)
^^^^^^^^^^^^^^^^^^^

This exercise isolates **Symbol Synchronization** (also called **symbol timing recovery**), a critical DSP block that aligns the receiver's sampling clock with the transmitter's symbol boundaries. Understanding symbol sync is essential for implementing any digital modulation scheme.

**Setup:**

#. Connect loopback cable between TX1 and RX1

   .. figure:: ../images/hw_setup/pluto_loopback_setup.jpg
      :align: center
      :width: 45em

      Pluto SDR with loopback cable connecting TX to RX

#. Open GNU Radio Companion:

   .. shell::
      :user: analog
      :group: analog
      :show-user:

      $ gnuradio-companion

#. Load the Symbol Sync flowgraph:

   * Click **File** → **Open**
   * Navigate to: ``~/Desktop/exercises/9-quadrature-phase-shift-keying-qpsk/symbol-sync``
   * Open: ``symbol_sync_loopback_pluto.grc``

**Flowgraph Architecture:**

.. figure:: images/exercises/qpsk_symbol_sync/qpsk_symbol_sync_gnuradio_schematic.png
   :align: center
   :width: 45em

   QPSK flowgraph with Symbol Sync block

The flowgraph contains:

* **Transmitter**: Random bits → QPSK modulator → RRC pulse shaping → Pluto TX
* **Receiver path 1** (without Symbol Sync): Pluto RX → Constellation plot
* **Receiver path 2** (with Symbol Sync): Pluto RX → FLL → Symbol Sync → Constellation plot

This side-by-side comparison shows the effect of proper symbol timing.

**Steps:**

#. Run the flowgraph:

   * Click the **Run** button (green arrow)
   * Wait for constellation plots to appear

#. **Observe the constellation WITHOUT Symbol Sync:**

   The first constellation plot shows the received signal with:

   * **FLL applied**: Frequency offset corrected (spectrum centered at DC)
   * **NO symbol sync**: Still sampling at 4 samples per symbol (oversampled)
   * **NO matched filter**: RRC filter not yet applied

   .. figure:: images/exercises/qpsk_symbol_sync/qpsk_symbol_sync_gnuradio_result1.png
      :align: center
      :width: 45em

      All symbols have same amplitude on constellation but I/Q still varying due to remaining frequency/phase offset

   **What you'll see:**

   * **4 samples per symbol**: Each QPSK symbol appears as a cluster of 4 points
   * **Trajectory lines**: Can see the transitions between symbols (not just decision points)
   * **Blurred constellation**: Hard to identify the 4 QPSK decision regions
   * **Variable amplitude**: Symbol magnitudes are inconsistent

   **Why this happens:**

   * Sampling at 4 SPS means you capture intermediate points during symbol transitions
   * Haven't identified the optimal sampling instant within each symbol
   * Matched filter (RRC) hasn't been applied yet

#. **Observe the constellation WITH Symbol Sync:**

   The second constellation plot shows the same signal after Symbol Sync:

   * **1 sample per symbol**: Downsampled to symbol rate
   * **Matched filter applied**: RRC filter provides optimal SNR
   * **Optimal sampling instants**: Only the decision points, not transitions

   .. figure:: images/exercises/qpsk_symbol_sync/qpsk_symbol_sync_gnuradio_result2.png
      :align: center
      :width: 45em

      After symbol sync, constellation points have consistent amplitude

   .. figure:: images/exercises/qpsk_symbol_sync/qpsk_symbol_sync_gnuradio_result_plot1.png
      :align: center
      :width: 45em

      Symbol sync timing stays around 16 = sps setting

   .. figure:: images/exercises/qpsk_symbol_sync/qpsk_symbol_sync_gnuradio_result_plot2.png
      :align: center
      :width: 45em

      Symbol sync error stays around 0

   **What you'll see:**

   * **Tight symbol clusters**: All symbols have the same magnitude
   * **Four clear regions**: QPSK constellation is clearly visible
   * **No transition trails**: Only sampling at optimal decision instants
   * **Remaining rotation**: Phase/frequency offset still present (needs Costas Loop)

   **What changed:**

   * Symbol Sync found the optimal sampling phase within each symbol period
   * Downsampled from 4 SPS to 1 SPS
   * Applied matched filter (RRC) for maximum SNR

#. **Compare the two constellations side-by-side:**

   **Key differences:**

   +---------------------------+----------------------------------+----------------------------------+
   | **Aspect**                | **Without Symbol Sync**          | **With Symbol Sync**             |
   +===========================+==================================+==================================+
   | **Samples per symbol**    | 4 SPS (oversampled)              | 1 SPS (symbol rate)              |
   +---------------------------+----------------------------------+----------------------------------+
   | **Amplitude uniformity**  | Variable (transition samples)    | Constant (decision points only)  |
   +---------------------------+----------------------------------+----------------------------------+
   | **Constellation clarity** | Blurred, trajectory visible      | Clean, distinct symbol clusters  |
   +---------------------------+----------------------------------+----------------------------------+
   | **Matched filter**        | Not applied                      | Applied (optimal SNR)            |
   +---------------------------+----------------------------------+----------------------------------+
   | **ISI (Inter-Symbol       | High (wrong sampling instants)   | Minimal (optimal sampling)       |
   | Interference)**           |                                  |                                  |
   +---------------------------+----------------------------------+----------------------------------+

#. **Observe remaining impairments:**

   Even with Symbol Sync, you'll notice:

   * **Constellation rotation**: The QPSK points may not align with ±1±j
   * **Small residual frequency offset**: FLL doesn't correct perfectly

   These impairments will be addressed by the **Costas Loop** in the next exercise.

#. Stop the flowgraph:

   * Click the **Stop** button
   * Or middle-click on a plot → **Stop**

**DataX Exploration:**

Try modifying the flowgraph:

#. Remove FLL before Symbol Sync - observe how frequency offset affects timing recovery
#. Change Symbol Sync loop bandwidth (0.01 vs 0.1) - observe acquisition speed vs noise sensitivity
#. Add intentional sampling frequency offset (TX sample rate ≠ RX sample rate) - watch Symbol Sync track the drift

Costas Loop (Pluto)
^^^^^^^^^^^^^^^^^^^

This exercise isolates the **Costas Loop**, a phase-locked loop (PLL) that performs **carrier synchronization** by removing residual frequency and phase offsets. The Costas Loop is the final synchronization stage in a complete QPSK receiver, enabling accurate symbol demodulation.

**Setup:**

#. Connect loopback cable between TX1 and RX1

#. Open GNU Radio Companion:

   .. shell::
      :user: analog
      :group: analog
      :show-user:

      $ gnuradio-companion

#. Load the Costas Loop flowgraph:

   * Click **File** → **Open**
   * Navigate to: ``~/Desktop/exercises/9-quadrature-phase-shift-keying-qpsk/costas-loop``
   * Open: ``costas_loop_loopback_pluto.grc``

**Flowgraph Architecture:**

.. figure:: images/exercises/qpsk_costas_loop/qpsk_costas_loop_gnuradio_schematic.png
   :align: center
   :width: 45em

   QPSK flowgraph with Costas Loop for fine frequency and phase correction

The flowgraph contains:

* **Transmitter**: Random bits → QPSK modulator → RRC pulse shaping → Pluto TX
* **Receiver (before Costas)**: Pluto RX → FLL → Symbol Sync → Constellation plot
* **Receiver (after Costas)**: ... → Costas Loop → Constellation plot

This side-by-side comparison shows the Costas Loop's effect on carrier synchronization.

**Steps:**

#. Run the flowgraph:

   * Click the **Run** button (green arrow)
   * Wait for constellation plots to appear

#. **Observe the constellation BEFORE Costas Loop:**

   The first constellation plot shows the received signal after FLL and Symbol Sync but BEFORE Costas Loop:

   * **Frequency mostly corrected**: Spectrum centered near DC (FLL worked)
   * **Timing synchronized**: 1 sample per symbol, clean symbol clusters (Symbol Sync worked)
   * **Residual rotation**: Constellation slowly rotates or has fixed offset
   * **Phase ambiguity**: Might be rotated by 0°, 90°, 180°, or 270°

   .. figure:: images/exercises/qpsk_costas_loop/qpsk_costas_loop_example_result1.png
      :align: center
      :width: 45em

      Symbols are now separated as expected, transitions in eye diagrams are less noisy

   **What you'll see:**

   * **Slow rotation**: Constellation spins slowly (residual frequency offset ~10-100 Hz)
   * **OR fixed rotation**: Constellation locked at wrong angle (phase offset only)
   * **Clear symbol clusters**: Symbol Sync already gave us good sampling instants
   * **Wrong decision regions**: Symbols don't align with ±1±j

   **Why this happens:**

   * FLL corrects coarse frequency offset but leaves small residual
   * No mechanism yet to track fine frequency drift or phase offset
   * Symbol decisions would have high error rate (symbols near decision boundaries)

#. **Observe the constellation AFTER Costas Loop:**

   The second constellation plot shows the same signal after Costas Loop:

   * **No rotation**: Constellation is stationary
   * **Aligned with decision regions**: Symbols at ±1±j (or 90° multiples)
   * **Stable phase**: Tracking and correcting any remaining drift

   .. figure:: images/exercises/qpsk_costas_loop/qpsk_costas_loop_example_result2.png
      :align: center
      :width: 45em

      Clean QPSK constellation after Costas Loop correction

   You can tweak the bandwidth of the Costas Loop and see how it influences the error signal
   and the constellation plot. You can also add a phase shift in radians after Costas Loop.

   .. figure:: images/exercises/qpsk_costas_loop/qpsk_costas_loop_example_result_plot.png
      :align: center
      :width: 45em

      Error signal centered around 0, Phase Correction signal between 0 and 2π

   **What you'll see:**

   * **Stationary constellation**: No rotation, even over long observations
   * **Aligned symbols**: Points cluster tightly around ±1±j (ideal QPSK positions)
   * **Minimal phase jitter**: Small random variations due to noise, but well-controlled
   * **Ready for demodulation**: Symbol decisions can now be made accurately

   **What the Costas Loop did:**

   * Detected the phase error using the ``I × Q`` error function
   * Generated a phase correction signal via the loop filter and NCO
   * Applied correction by rotating the input signal
   * Continuously tracked and corrected residual frequency drift

#. **Compare the two constellations side-by-side:**

   **Key differences:**

   +---------------------------+----------------------------------+----------------------------------+
   | **Aspect**                | **Before Costas Loop**           | **After Costas Loop**            |
   +===========================+==================================+==================================+
   | **Rotation**              | Slowly rotating or fixed offset  | Stationary (locked)              |
   +---------------------------+----------------------------------+----------------------------------+
   | **Phase alignment**       | Random (0°, 90°, 180°, 270°)     | Aligned with decision regions    |
   +---------------------------+----------------------------------+----------------------------------+
   | **Frequency offset**      | Small residual (±100 Hz)         | Fully corrected (<1 Hz)          |
   +---------------------------+----------------------------------+----------------------------------+
   | **Symbol decisions**      | High error rate                  | Low error rate (near optimal)    |
   +---------------------------+----------------------------------+----------------------------------+
   | **Demodulation ready**    | No                               | Yes                              |
   +---------------------------+----------------------------------+----------------------------------+

#. **Observe phase ambiguity resolution:**

   **Important**: The Costas Loop locks to one of **four possible phase states** (0°, 90°, 180°, 270°) because QPSK has 4-fold rotational symmetry.

   * Run the flowgraph multiple times
   * Notice the constellation may lock to different rotations
   * All four rotations are valid Costas Loop lock points

   **Why this happens:**

   * QPSK modulated signal has 90° rotational symmetry
   * Costas Loop error function has the same symmetry
   * Cannot distinguish between the four rotations without additional information

   **How production systems resolve this:**

   * **Differential encoding**: Encode information in phase transitions, not absolute phase
   * **Pilot symbols**: Send known symbols for absolute phase reference
   * **Framing**: Use frame headers with known patterns to detect rotation

   In this flowgraph, differential encoding is used, so the 90° phase ambiguity doesn't affect data recovery.

#. **Experiment with loop bandwidth:**

   Locate the Costas Loop block parameters:

   * **Loop bandwidth**: Default ~0.01 to 0.05 rad/sample

   Try different values:

   * **Higher bandwidth (0.1)**: Faster lock, more phase jitter, less stable
   * **Lower bandwidth (0.001)**: Slower lock, less jitter, more stable

   Observe how acquisition time and noise sensitivity change.

#. Stop the flowgraph:

   * Click the **Stop** button
   * Or middle-click on a plot → **Stop**

**DataX Challenge:**

Modify the flowgraph to:

#. Remove the FLL block before Costas Loop
#. Add a large frequency offset (~50 kHz)
#. Observe whether Costas Loop alone can acquire lock (hint: it usually cannot - FLL is essential)
#. Restore FLL and observe two-stage frequency correction: FLL (coarse) → Costas (fine)

10. Doppler Radar with GNU Radio (Pluto)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. note::

   **Bonus exercise.** This is an optional bonus exercise — feel free to pick and
   choose which bonus exercises you try.

The Doppler effect causes a frequency shift when there is relative motion between radar and target.
This exercise creates a continuous-wave radar using GNU Radio Companion.

The SDR transmits a CW signal at 2.5 GHz. When the signal reflects off your moving hand,
the received frequency shifts - higher pitch when moving toward, lower when moving away.

.. figure:: images/exercises/pluto_exercises/doppler_radar/filter_frequency_diagram.png
   :alt: Band Pass and Reject Filters
   :align: center
   :width: 40em

   Band Reject Filter removes carrier, Band Pass Filter isolates Doppler shift.

**Pluto**

Follow these steps:

#. Make the following setup using Pluto and connect it to your PC:

   .. figure:: ../images/hw_setup/pluto_qpsk_setup.jpg
      :alt: Pluto SDR Doppler Radar Setup
      :align: center
      :width: 20em

      Pluto SDR setup for Doppler radar experiment

#. Open the terminal by simultaneously pressing **Ctrl + Alt + T** on your keyboard.

#. Type the following command in the terminal to open GNU Radio Companion and press Enter:

   .. shell::
      :user: analog
      :group: analog
      :show-user:

      $ gnuradio-companion

#. In GNU Radio Companion, open **doppler_radar.grc** from
   ``~/Desktop/exercises/10-doppler-radar``.

   .. figure:: images/exercises/pluto_exercises/doppler_radar/gnu_radio_doppler_schematic.png
      :alt: Doppler Radar GNU Radio Flowgraph
      :align: center
      :width: 40em

      GNU Radio flowgraph for the Doppler radar experiment showing signal processing blocks.

#. To run the flowgraph, press on the green arrow from the top function bar as indicated below.

   .. figure:: images/exercises/pluto_exercises/doppler_radar/run_grc.png
      :alt: Run GNU Radio Flowgraph
      :align: center
      :width: 40em

      Run the GNU Radio flowgraph for Doppler radar experiment

#. Move your hand toward and away from the antennas and observe how the sound and the frequency
   of the received harmonic changes in real time plots.

   The six plots show the received signal at different processing stages: top row displays
   time-domain waveforms, bottom row shows frequency-domain FFT plots where the Doppler shift
   peak moves left (hand moving away) or right (hand moving toward) from the center frequency.

   .. figure:: images/exercises/pluto_exercises/doppler_radar/doppler_plots.png
      :alt: Doppler Radar Principle
      :align: center
      :width: 40em

      Doppler radar principle: the moving hand reflects the transmitted signal back to the
      Rx antenna, shifting the received frequency by ±Δf.


.. note::

   The Doppler radar exercise is only available for the ADALM-Pluto. Jupiter does not
   support this exercise.


11. Enabling 2nd TX and RX Channels (Pluto)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This exercise demonstrates how to enable and use both TX/RX channel pairs on the AD9361
transceiver in Pluto. Using PyADI-IIO, you can reuse the code and run it on different SDRs
like Pluto, Talise, Jupiter, ADSY1100 (Apollo SoM) and more.

**Prerequisites:**

* **Pluto hack**: `Customizing Pluto <https://analogdevicesinc.github.io/system-level/tools/pluto/users/customizing/#configuration-via-u-boot>`__
* **Pluto firmware update**: `Firmware Update Guide <https://wiki.analog.com/university/tools/pluto/users/firmware>`__

**Hardware Modification:**

To access the 2nd TX and RX channels, you need to add U.FL to SMA cables on Rx2 and Tx2:

.. figure:: images/exercises/mimo/pluto_hardware_mod.png
   :align: center
   :width: 45em

   Hardware modification: Add U.FL to SMA cables on Rx2 and Tx2

**Cable Part Information:**

* **Manufacturer Part Number**: CAB.011 (Taoglas)
* **DigiKey Link**: `CAB.011 on DigiKey <https://www.digikey.com/en/products/detail/taoglas-limited/CAB-011/2332725>`__

**Steps:**

#. Open the Python script in VScode IDE:

   .. shell::
      :user: analog
      :group: analog
      :show-user:

      $ code ~/Desktop/exercises/11-enabling-2nd-tx-and-rx-channels/python_loopback_sine_pluto_2rx_2tx.py

#. **Examine the code changes** to enable Tx2 and Rx2.

   The key additions/changes to the code are:

   .. code-block:: python
      :linenos:
      :lineno-start: 1
      :class: code-spaced

      import adi
      import numpy as np
      import matplotlib.pyplot as plt

      # Create SDR object
      sdr = adi.Pluto("ip:pluto.local")

      # Configure for 2×2 MIMO operation
      sdr.rx_enabled_channels = [0, 1]  # Enable RX1 and RX2
      sdr.tx_enabled_channels = [0, 1]  # Enable TX1 and TX2

      # Set sample rate (shared by all channels)
      sdr.sample_rate = int(3e6)  # 3 MSPS

      # Set RX buffer size (samples per channel)
      sdr.rx_buffer_size = 2**14  # 16384 samples per channel

      # Set LO frequency (shared by all channels - phase coherent)
      sdr.rx_lo = int(2.4e9)  # 2.4 GHz
      sdr.tx_lo = int(2.4e9)  # 2.4 GHz

      # Set individual channel gains
      sdr.rx_hardwaregain_chan0 = 0  # RX1 gain = 0 dB
      sdr.rx_hardwaregain_chan1 = 0  # RX2 gain = 0 dB
      sdr.tx_hardwaregain_chan0 = -10  # TX1 attenuation = -10 dB
      sdr.tx_hardwaregain_chan1 = -10  # TX2 attenuation = -10 dB

      # Generate different complex sinusoids for each TX channel
      N = 2**14
      fc0 = int(0.02e6)  # TX1: 20 kHz tone
      fc1 = int(0.1e6)   # TX2: 100 kHz tone
      ts = 1 / sdr.sample_rate
      t = np.arange(0, N * ts, ts)

      # TX1 signal: 20 kHz complex sinusoid
      tx1_signal = np.exp(1j * 2 * np.pi * fc0 * t) * 0.9

      # TX2 signal: 100 kHz complex sinusoid
      tx2_signal = np.exp(1j * 2 * np.pi * fc1 * t) * 0.9

      # Interleave TX samples: [tx1[0], tx2[0], tx1[1], tx2[1], ...]
      tx_interleaved = np.empty(N * 2, dtype=np.complex64)
      tx_interleaved[0::2] = tx1_signal  # Even indices = TX1
      tx_interleaved[1::2] = tx2_signal  # Odd indices = TX2

      # Transmit interleaved buffer
      sdr.tx(tx_interleaved)

      # Receive samples (automatically interleaved)
      rx_interleaved = sdr.rx()

      # De-interleave RX samples
      rx1_samples = rx_interleaved[0::2]  # Even indices = RX1
      rx2_samples = rx_interleaved[1::2]  # Odd indices = RX2

      # Plot results
      plt.figure(figsize=(12, 8))

      # RX1 spectrum (should show 20 kHz tone from TX1→RX1 loopback)
      plt.subplot(2, 2, 1)
      plt.psd(rx1_samples, NFFT=1024, Fs=sdr.sample_rate / 1e6)
      plt.title("RX1 Spectrum (TX1→RX1 Loopback)")
      plt.xlabel("Frequency (MHz)")

      # RX2 spectrum (should show 100 kHz tone from TX2→RX2 loopback)
      plt.subplot(2, 2, 2)
      plt.psd(rx2_samples, NFFT=1024, Fs=sdr.sample_rate / 1e6)
      plt.title("RX2 Spectrum (TX2→RX2 Loopback)")
      plt.xlabel("Frequency (MHz)")

      # RX1 time domain
      plt.subplot(2, 2, 3)
      plt.plot(t[:100], rx1_samples.real[:100], label="I (real)")
      plt.plot(t[:100], rx1_samples.imag[:100], label="Q (imag)")
      plt.title("RX1 Time Domain")
      plt.xlabel("Time (s)")
      plt.legend()

      # RX2 time domain
      plt.subplot(2, 2, 4)
      plt.plot(t[:100], rx2_samples.real[:100], label="I (real)")
      plt.plot(t[:100], rx2_samples.imag[:100], label="Q (imag)")
      plt.title("RX2 Time Domain")
      plt.xlabel("Time (s)")
      plt.legend()

      plt.tight_layout()
      plt.show()

   **Key Code Patterns:**

   * **Enable channels**: ``sdr.rx_enabled_channels = [0, 1]``
   * **Individual gain control**: ``sdr.rx_hardwaregain_chan0`` and ``sdr.rx_hardwaregain_chan1``
   * **Sample interleaving**: TX/RX buffers alternate between channels
   * **De-interleaving**: ``rx1 = rx_interleaved[0::2]`` (even), ``rx2 = rx_interleaved[1::2]`` (odd)

#. Run the script from the terminal with ``python3 python_loopback_sine_pluto_2rx_2tx.py``.

#. Observe the 2Rx 2Tx loopback results showing independent reception on both channels.

.. workshop-guide-end
