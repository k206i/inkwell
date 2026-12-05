<script setup lang="ts">
import { IonContent, IonPage } from '@ionic/vue';
import { computed, ref } from 'vue';
import { useRoute } from 'vue-router';
import styles from './machineTaskPage.module.scss';
import actionButton from '@/assets/styles/actionButton.module.scss';
import AppHeader from '@/components/AppHeader/appHeader.vue';
import PaperSheet from '@/components/PaperSheet/paperSheet.vue';
import UiGapOptions from '@/components/Ui/GapOptions/uiGapOptions.vue';
import { getRuleById } from '@/api/getRuleById';
import type { TRule } from '@/api/getRules';
import { fillGaps, getGaps, parseGaps, type TGap, type TTextPart } from '@/composables/parseGaps';
import { declineUnit } from '@/composables/declineUnit';
import { shuffle } from '@/composables/shuffle';
import { addInk, appStore, recordAnswer } from '@/store/appStore';
import { appVars } from '@/configApp';

type TResult = 'idle' | 'right' | 'wrong';

const route = useRoute();
const rule = ref< TRule | null >( null );
const isLoaded = ref< boolean >( false );
const deck = ref< number[] >( [] ); // перемешанные номера вопросов
const position = ref< number >( 0 );
const attempt = ref< number >( 0 ); // ключ экрана: новый вопрос рисуется заново
const active = ref< number >( 0 );
const drafts = ref< ( string | null )[] >( [] );
const result = ref< TResult >( 'idle' );
const earned = ref< number >( 0 );

const question = computed( (): string => rule.value?.questions[deck.value[position.value]] ?? '' );
const parts = computed( (): TTextPart[] => parseGaps( question.value ));
const gaps = computed( (): TGap[] => getGaps( parts.value ));
const answerText = computed( (): string => fillGaps( parts.value, gaps.value.map( ( gap: TGap ) => gap.answer )));
const shuffledOptions = computed( (): string[][] => gaps.value.map( ( gap: TGap ) => shuffle( gap.options )));
const activeGap = computed( (): TGap | null => result.value === 'idle' ? gaps.value[active.value] ?? null : null );

// Слабое правило: есть ошибки среди последних попыток в реставрации
const isWeak = computed( (): boolean => rule.value ? ( appStore.ruleHistory[rule.value.id] ?? [] ).includes( false ) : false );
const dropsPerAnswer = computed( (): number => isWeak.value ? appVars.machine.dropsPerWeakAnswer : appVars.machine.dropsPerAnswer );

const resetQuestion = () => {
  active.value = 0;
  drafts.value = gaps.value.map( () => null );
  result.value = 'idle';
  attempt.value += 1;
};

// Каждый вопрос по разу за круг, и новый круг не начинается с только что показанного
const shuffleDeck = ( last: number | null ): number[] => {
  const indexes: number[] = shuffle([ ...( rule.value?.questions ?? [] ).keys() ]);

  if ( indexes.length > 1 && indexes[0] === last ) {
    [ indexes[0], indexes[1] ] = [ indexes[1], indexes[0] ];
  }

  return indexes;
};

getRuleById( String( route.params.ruleId )).then( ( found: TRule | null ) => {
  rule.value = found;
  isLoaded.value = true;
  deck.value = shuffleDeck( null );
  resetQuestion();
});

const onAnswer = () => {
  const isRight: boolean = gaps.value.every( ( gap: TGap ) => drafts.value[gap.index] === gap.answer );
  const ruleId: string = rule.value?.id ?? '';

  if ( !isRight ) {
    recordAnswer( ruleId, false, false );
    result.value = 'wrong';

    return;
  }

  const before: number = appStore.ink;

  addInk( dropsPerAnswer.value );
  recordAnswer( ruleId, true, true );
  earned.value = appStore.ink - before;
  result.value = 'right';
};

const onSelect = ( index: number ) => {
  if ( result.value !== 'idle' ) {
    return;
  }

  active.value = index;
};

// Ответ проверяется сразу, как только заполнен последний пропуск
const onChoose = ( option: string ) => {
  drafts.value = drafts.value.map( ( draft: string | null, index: number ) => index === active.value ? option : draft );
  active.value = drafts.value.findIndex( ( draft: string | null ) => draft === null );

  if ( active.value === -1 ) {
    onAnswer();
  }
};

const onNext = () => {
  if ( position.value + 1 < deck.value.length ) {
    position.value += 1;
  } else {
    deck.value = shuffleDeck( deck.value[position.value] );
    position.value = 0;
  }

  resetQuestion();
};
</script>

<template>
  <ion-page>
    <AppHeader page-name="Автомат чернил" />

    <ion-content :fullscreen="true" :scroll-y="false">
      <div :class="styles.machineTaskPage">
        <div :class="styles.machineTaskPage__text">
          <div :class="styles.machineTaskPage__column">
            <p v-if="isLoaded && !rule">Задание не найдено.</p>

            <template v-if="rule">
              <p :class="styles.machineTaskPage__reward">
                За верный ответ {{ dropsPerAnswer }} {{ declineUnit( dropsPerAnswer, 'drop' ) }}<template v-if="isWeak">: это правило сейчас в числе слабых</template>
              </p>

              <section :class="styles.machineTaskPage__rule">
                <h2 :class="styles.machineTaskPage__title">{{ rule.title }}</h2>
                <p v-for="( paragraph, index ) in rule.text" :key="index">{{ paragraph }}</p>
              </section>

              <PaperSheet
                  :key="attempt"
                  :active="active"
                  :drafts="drafts"
                  :parts="parts"
                  :results="[]"
                  @select="onSelect"
                  screen
              />
            </template>
          </div>
        </div>

        <div v-if="rule" :class="styles.machineTaskPage__panel">
          <UiGapOptions
              v-if="activeGap"
              :options="shuffledOptions[activeGap.index]"
              @choose="onChoose"
          />

          <div v-if="result !== 'idle'" :class="styles.machineTaskPage__actions">
            <p v-if="result === 'right'" :class="styles.machineTaskPage__result">
              Верно!
              <template v-if="earned > 0">+{{ earned }} {{ declineUnit( earned, 'drop' ) }}</template>
              <template v-else>Чернильница полна.</template>
            </p>

            <p v-else :class="styles.machineTaskPage__result">
              Неверно.<br />
              Правильно: {{ answerText }}
            </p>

            <button
                :class="[
                  actionButton.actionButton,
                  styles.machineTaskPage__button,
                ]"
                type="button"
                @click="onNext"
            >
              Дальше
            </button>
          </div>
        </div>
      </div>
    </ion-content>
  </ion-page>
</template>
