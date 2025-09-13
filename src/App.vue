<template>
  <Score :win_count="this.win_count" :lose_count="this.lose_count" />
  <div v-if="this.options">
    <h1 v-html="this.question"></h1>
    <div v-for="option in this.options" :key="option">
      <input
        type="radio"
        name="options"
        :value="option"
        :disabled="this.answerSubmitted"
        v-model="this.choosedAnswer"
      />
      <label v-html="option"></label>
      <br />
    </div>
    <button
      v-if="!this.answerSubmitted"
      class="send"
      @click="this.submitAnswers()"
    >
      Send
    </button>
    <section v-if="this.answerSubmitted">
      <div v-if="this.choosedAnswer === this.correctAnswer">
        <h4 v-html="`Correct, the answer is: ${this.correctAnswer}`"></h4>
      </div>
      <div v-if="this.choosedAnswer != this.correctAnswer">
        <h4 v-html="`Wrong!, correct answer is: ${this.correctAnswer}`"></h4>
      </div>
      <button @click="this.getNewQuestion()" class="send">Next question</button>
    </section>
  </div>
</template>

<script>
import Score from "./components/Score.vue";
export default {
  name: "App",
  components: {
    Score,
  },

  data() {
    return {
      question: undefined,
      incorrectAnswers: [],
      correctAnswer: undefined,
      choosedAnswer: undefined,
      answerSubmitted: false,
      win_count: 0,
      lose_count: 0,
    };
  },

  computed: {
    options() {
      let options = [...this.incorrectAnswers];
      options.splice(
        Math.round(Math.random() * options.length),
        0,
        this.correctAnswer
      );
      return options;
    },
  },

  methods: {
    submitAnswers() {
      if (!this.choosedAnswer) {
        alert("Please choose an answer");
        return;
      } else {
        this.answerSubmitted = true;
        if (this.choosedAnswer === this.correctAnswer) {
          this.win_count++;
        } else {
          this.lose_count++;
        }
      }
    },
    getNewQuestion() {
      this.answerSubmitted = false;
      this.axios
        .get("https://opentdb.com/api.php?amount=1")
        .then((response) => {
          this.question = response.data.results[0].question;
          this.incorrectAnswers = response.data.results[0].incorrect_answers;
          this.correctAnswer = response.data.results[0].correct_answer;
        });
    },
  },

  created() {
    this.getNewQuestion();
  },
};

//https://opentdb.com/api.php?amount=1
</script>

<style lang="scss">
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin: 60px auto;
  max-width: 960px;

  input[type="radio"] {
    margin: 12px 4px;
  }
}

button.send {
  margin-top: 12px;
  height: 40px;
  min-width: 120px;
  padding: 0 16px;
  color: #fff;
  background-color: #1867c0;
  border: 1px solid #1867c0;
  cursor: pointer;
}
</style>
