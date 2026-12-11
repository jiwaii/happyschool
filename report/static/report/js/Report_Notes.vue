<template>
    <BContainer>
        <div class="toast-container position-fixed p-3">
            <BToast
                variant="success"
                v-model="showSaveAlert"
                class="top-0 start-0"
                dismissible
            >
                Points sauvegardés
            </BToast>
            <BToast
                v-model="showErrorAlert"
                variant="danger"
                class="top-0 start-0"
                dismissible
            >
                {{ msgError }}
            </BToast>
        </div>
        <h2 v-if="cotationInfo">
            {{ cotationInfo.title }}
        </h2>
        <h3 v-if="cotationInfo">
            Sur {{ toIntDecimalParser(cotationInfo.max_note) }} points
        </h3>
        <BRow>
            <BCol
                id="nav-info"
                sm="2"
            >
                <div class="d-grid gap-2">
                    <BButton
                        v-if="cotationInfo"
                        :to="`/cotation/${cotationInfo.given_course}`"
                    >
                        Retour
                    </BButton>
                    <BButton
                        @click="save()"
                        variant="success"
                    >
                        Enregistrer les notes
                    </BButton>
                </div>
            </BCol>
            <BCol
                v-if="notesList"
            >
                <!-- T-HEAD  -->
                <BRow
                    class="note-header"
                >
                    <BCol>
                        Nom : points enregistrés
                    </BCol>
                    <BCol
                        sm="2"
                        lg="2"
                    >
                        Points
                    </BCol>
                    <BCol
                        sm="6"
                    >
                        Commentaires
                    </BCol>
                    <!-- T-DATA -->
                </BRow>
                <div
                    v-for="note in notesList"
                    :key="note.id"
                >
                    <NoteRow
                        :note="note"
                    />
                </div>
            </BCol>
            <!-- <BCol cols="3">
                <BTable
                    striped
                    responsive="sm"
                    :items="studentsInCourse"
                    :fields="studentFields"
                >
                    <template #cell(student)="data">
                        {{ data.item.student_level.student.first_name }}
                        {{ data.item.student_level.student.last_name }}
                        {{ data.item.student_level.classe.year }}{{ data.item.student_level.classe.letter.toUpperCase() }}
                    </template>
                </BTable>
            </BCol> -->
        </BRow>
    </BContainer>
</template>

<script>
import axios from "axios";
import NoteRow from "./Report_NotesRow.vue";

const token = { xsrfCookieName: "csrftoken", xsrfHeaderName: "X-CSRFToken" };

export default {
    props: {
        cotationId: {
            type: String,
            default: "0",
        },
        givencourseId: {
            type: String,
            default: "0",
        },
    },
    components: {
        NoteRow,

    },
    data: function () {
        return {
            notesList: [],
            existingNotesList: [],
            studentsInCourse: [],
            cotationInfo: null,
            studentFields: [
                {
                    key: "student",
                    label: "Participants du cours",
                },
            ],
            showSaveAlert: 0,
            showErrorAlert: 0,
            msgError: "",
            toIntDecimalParser: (value) => {
                return Intl.NumberFormat("fr-BE", { minimumFractionDigits: 0, maximumFractionDigits: 2 }).format(value).toString();
            },
        };
    },
    methods: {
        getNotesList() {
            let promises = [
                axios.get(`/report/api/cotation/${this.cotationId}`),
                axios.get(`/report/api/studentlevelcourse/?course=${this.givencourseId}`),
                axios.get(`/report/api/note/?cotation=${this.cotationId}`),
            ];
            Promise.all(promises).then(
                (response) => {
                    // Create a blank form for each student in course
                    // And fill them with existing note
                    this.cotationInfo = response[0].data;
                    this.studentsInCourse = response[1].data.results;
                    this.existingNotesList = response[2].data.results;
                    // console.log(this.existingNotesList);
                    // console.log(this.studentsInCourse);
                    this.notesList = this.studentsInCourse.map((st) => {
                        delete st.date_end;
                        delete st.date_start;
                        delete st.id;
                        st.student_info = st.student_level;
                        st.student_level = st.student_level.id;
                        st.note = null;
                        st.max_note = this.cotationInfo.max_note;
                        st.cotation = this.cotationId;
                        const noteMatch = this.existingNotesList.find(n => n.student_level === st.student_level);
                        console.log(noteMatch);
                        if (noteMatch) {
                            st.id = noteMatch.id;
                            st.note = noteMatch.note;
                            st.comment = noteMatch.comment;
                        }
                        return st;
                    });
                    console.log(this.notesList);

                    // this.studentsInCourse.forEach((item) => {
                    //     let formNote = {
                    //         // id: null,
                    //         note: null,
                    //         comment: null,
                    //         cotation: this.cotationId,
                    //         student_level: item.student_level.id,
                    //         student_info: item.student_level,
                    //     };
                    //         // IF STUDENT HAVE A NOTE IN THE COTATION:
                    //         // Add note's ID, NOTE and COMMENT
                    //     this.existingNotesList.forEach((exitingNote) => {
                    //         if (item.student_level.id == exitingNote.student_level) {
                    //             formNote.comment = exitingNote.comment;
                    //             formNote.id = exitingNote.id;
                    //             formNote.note = exitingNote.note;
                    //             formNote.max_note = exitingNote.max_note;
                    //         };
                    //     });
                    //     this.notesList.push(formNote);
                    // });
                },
            );
        },
        save() {
            const promisesNotes = this.notesList
                .filter(n => n.note && !isNaN(n.note) && n.note >= 0)
                .map((n) => {
                    if ("id" in n) {
                        return axios.put(`/report/api/note/${n.id}/`, n, token);
                    }
                    return axios.post("/report/api/note/", n, token);
                });
            Promise.all(promisesNotes).then(
                () => {
                    console.log(promisesNotes);
                    this.showSaveAlert = 2000;
                },
            ).catch(
                (error) => {
                    console.log(error);
                    this.msgError = "Problème survenue durant la sauvegardes des notes";
                    this.showErrorAlert = 5000;
                },
            );
        },
    },
    mounted: function () {
        this.getNotesList();
    },
};

</script>
