# Lab 4- Fine Tuning an LLM with LoRA

**Platform:** Google Colab (Tesla T4 GPU)
**Model:** Qwen/Qwen2.5-0.5B-Instruct
**Packages:** Transformers, Datasets, PEFT and TRL

## Objective

I fine tuned an instruction-tuned language model, focusing it on a defined domain. I selected a made-up ‘university shop’, named Campus Essentials, as the domain and utilised LoRA to enable the Qwen 2.5 0.5B model to respond to queries about Campus Essentials’ products, costs and facilities.

## Dataset & implementation

I developed a dataset, comprising 30 question and answer items relating to Campus Essentials. There were no repeated questions and no missing data. It covered topics such as products, costs, opening times, accepted methods of payment, return policies, booking and offers.

Following loading of the Qwen 2.5 0.5B instruction-tuned model, I structured my data according to its chat template. LoRA was then set up with a defined rank of 8 and attached to both the attention and feed forward projection model components. I fine-tuned the model with TRL’s 'SFTTrainer' and performed 3 epochs of training at a learning rate of 0.0002.

Training occurred on a Tesla T4 GPU (14.56 GB RAM). The base model comprised **494,032,768** parameters and after LoRA setup, there were **4,399,104** (around 0.88%) parameters available for training. Training was completed in 12 update steps and resulted in a training loss value of **2.45**.

## Results

As training progressed, the training loss reduced. The training loss curves are shown below.

![Three-epoch training loss](screenshots/loss_curve.png)

![Training loss comparison: 3 vs 10 epochs](screenshots/loss_comparison.png).

The fine-tuned LoRA adapter was stored and both the original and fine-tuned models were analysed in relation to identical sets of 3 questions. Although the wording of these questions were different, they were related to facts taken from the training data. A **BLEU score of 5.37** was achieved by the fine-tuned, compared to **0.36** achieved by the original model.

Although the BLEU score improved, the fine-tuned model did not offer accurate responses always. For instance, it responded with a price in dollars for the StudyPack Mini, whereas the correct price is LKR 875. Likewise, the fine-tuned model’s response to the booking query was not wholly explicit in identifying the 36-hour time frame. Therefore, although there was greater resemblance to reference answers, the fine-tuned model did not always deliver fully accurate domain-specific information.

Full prompts, model responses, the BLEU analysis and training results are detailed in `notebooks/Lab_04_Fine_Tuning_LoRA.ipynb`.

## Observations and challenges

During the first attempt to fine tune the model, I faced issues relating to package version incompatibility. Whilst trying to run `get_peft_model()` I discovered that, despite having installed torchao 0.10.0, PEFT needed a version of this package > 0.16.0. This problem was due to environment dependencies and not an issue relating to the LoRA set-up. I removed the superfluous torchao package and re-started the Colab environment. Subsequently, I fine-tuned my model on the Tesla T4 GPU.

This investigation further illustrated that a greater BLEU score does not always equate to a model having completely correctly learnt information. Although the fine-tuned model was better attuned to the shop domain than the origin model, it still occasionally provided erroneous or incomplete information. I think that both the relatively modest size of my dataset (30 items) and the restricted extent of training steps have significant implications for this outcome.

## Conclusions

I was able to successfully fine-tune the Qwen 2.5 0.5B model for the Campus Essentials domain using LoRA. Around 0.88% of the model’s parameters could be trained and training occurred on a Tesla T4 GPU. When comparing with the original model, the fine-tuned model received a greater BLEU score for the 3 analysis questions. Nonetheless, its responses were not always factually correct. This investigation also emphasised the drawbacks of using solely BLEU scores to assess the outcomes of a limited scale fine-tuning exercise.

## Learning outcomes

Within this practical I learnt how to construct a compact instruction dataset, structure data in accordance with a model’s chat template, implement LoRA and supervise fine-tune a model using 'SFTTrainer'. Further, I learnt how to ascertain GPU and RAM availability for model training. I also developed skills in storing and re-loading adapters and in analysing both a base and adapted model in relation to common questions. Investigation of the package version incompatibility underlined that alongside appropriate model code, suitable versions of associated packages are also critical for successful fine-tuning. The most important learning was, recognising the importance of assessing a model’s responses directly in addition to referencing any quantitative evaluation metric.

## References

Hugging Face Transformers: [Documentation](https://huggingface.co/docs/transformers/index)
Hugging Face PEFT: [LoRA documentation](https://huggingface.co/docs/peft/developer_guides/lora)
Hugging Face TRL: [SFTTrainer documentation](https://huggingface.co/docs/trl/sft_trainer)
Model: [Qwen/Qwen2.5-0.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct)