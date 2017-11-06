# What is stress?
In short, stress is the **disruption of homeostasis<sup>[1]</sup>**. This disruption can occur for two reasons such as _psychological stimuli_ and _physical stimuli_. These stimuli can be very different factors around us. High level noise, extremely hot and/or cold degrees can be given as examples to physical stimuli; various emotions and insomnia are examples to psychological stimuli. According to Hans Seyle (2011), stress is divided into three stages:
1. Alarm stage:
   1. Body identifies stressor.
   2. Adrenaline and cortisol(also known as stress hormone) are produced.
2. Resistance stage:
   1. Body tries to handle stress by using its resources.
3. Exhaustion stage:
   1. Body's resources are run out<sup>[2]</sup>.

Stress increases muscle tension of all muscles of the body, including vocal chords. Therefore, production of speech is affected directly or indirectly because of tension -which leads effects on physiological mictoremor that is present in speech-. **Microtremor** is, in short, low amplitude oscillation of reflex mechanism, and it controls the tension and the length of stressed muscle. Microtremor occurs because of _finite transmission delay_ between neurons to/from muscle. With the frequencies of microtremors, stress levels can be classified (such as 8-12 Hz. freq. for stressed person)<sup>[2]</sup>.

# Theory of Voice Stress Analysis
There is a basic term for all voice stress analysis processes, which is micro-muscle tremors (MMT). These microtremors also occur in muscles used to generate sound while producing speech. Vibration in 8 to 12 Hz range is valid for every muscles in the body, including vocal chords; and this range points the relaxed (neutral) voice <sup>[4]</sup>. Analysis process is accomplished by using different databases. The most known database is SUSAS (Speech Under Stress Database). This database includes five domains, consisting of various of stress and emotions. 44 speakers generated 16,000 isolated-word utterances. These five stress domains are:
1. Psychiatric Analysis Data (speech under fear, anxiety, and depression)
2. Talking Styles (fast, slow, soft, angry, loud, question, clear)
3. Single tracking computer response task or speech produced in noise (Lompard effect)
4. Dual tracking computer response task
5. Subject motion-fear tasks (G-force, Lompard effect, noise, fear)<sup>[5]</sup>

# Similar Works

## Speech Analysis Using Teager Energy Operator

Teager pointed that analysing speech signals according to energy required to generate signals. He also derived a nonlinear energy-tracking operator which is Teager Energy Operator (TEO). According to He, Lech, Memon, and Allen (2008), "The production of a speech signal could be regarded as an effect of amplitude and frequency modulation of separate oscillatory waves in the vocal tract. Therefore, speech signals could be modelled as a combination of several amplitude and frequency modulated (AM-FM) oscillatory components." <sup>[6]</sup>.

![Figure 1: Flowchart of the TEO-CB analysis[6].](http://imageshack.com/a/img923/1442/LQtk0l.jpg)

_Figure 1: Flowchart of the TEO-CB analysis <sup>[6]</sup>._


## Speech Stress Analysis based on Lie Detector for Loyalty Test

Lie detectors are used in especially military-based organizations. Blood pressure, ECG (pulse), EEG, number of eyes blinking per minute, lip movements, leg and hand movements are critical resources to find the result. Software application used for this system is focused on computer network system and neural network of human being <sup>[7]</sup>. Sample process is shown below:

"Police Enquiry Question: When you plan to rob the cash from the bank?
Normal Person: No sir, I came to deposit the cash, in the meanwhile they tried to snatch the cash from the casher.
Liar: I was not in the picture."<sup>[7]</sup>

![Figure 2: Police Enquiry (Police Voice)[7]](http://imageshack.com/a/img923/8622/OAaVVK.jpg)

_Figure 2: Police Enquiry (Police Voice) <sup>[7]</sup>_


![Figure 3: Voice Speech of a Normal Person (Normal Pitch)[7]](http://imageshack.com/a/img923/1833/jUGSl3.jpg)

_Figure 3: Voice Speech of a Normal Person (Normal Pitch) <sup>[7]</sup>_


![Figure 4: Voice Speech of an Abnormal Person (High Pitch)[7]](http://imageshack.com/a/img923/6929/plkVnn.jpg)

_Figure 4: Voice Speech of an Abnormal Person (High Pitch) <sup>[7]</sup>_


# What is Empirical Mode Decomposition?

We know that analyzing voice stress is a critical process for various areas like law enforcement and military. While analyzing voice of an individual, we should also consider detection of deception. Therefore, using physiological microtremor with other voice characteristics such as tone and pitch (knowledge of tremors with the signal processing) for VSA (voice stress analysis) products is much more suitable process<sup>[2]</sup>.

EMD (Empirical Mode Decomposition) is based on analyzing physical characteristics of the signal within divided time pieces. These decomposed numerous signals are known as IMFs (Intrinsic Mode Functions). These sets of signals must meet with following two conditions, according to Mbitiru, Tay, Zhang, and Adams (2008):

"1. The number of extrema and number of zero crossings throughout the dataset must
either be equal or differ by one at most."<sup>[3]</sup>

"2. At any point, the mean value of the envelope defined by local maxima and the
envelope defined by the local minima is zero."<sup>[3]</sup>


***
<sup>[1]</sup>According to [Dictionary.com](http://www.dictionary.com/browse/homeostasis): 
> The tendency of a system, especially the physiological system of higher animals, to maintain internal stability, owing to the coordinated response of its parts to any situation or stimulus that would tend to disturb its normal condition or function.

<sup>[2]</sup>Analysis of Stress in Speech Using Adaptive Empirical Mode Decomposition

<sup>[3]</sup>Analysis of Stress in Speech Using Empirical Mode Decomposition

<sup>[4]</sup>Evaluation of Voice Stress Analysis Technology

<sup>[5]</sup>Analysis and compensation of speech under stress and noise for environmental robustness in speech recognition

<sup>[6]</sup>Recognition of Stress in Speech using Wavelet Analysis and Teager Energy Operator

<sup>[7]</sup>Speech Stress Analysis based on Lie Detector for Loyalty Test