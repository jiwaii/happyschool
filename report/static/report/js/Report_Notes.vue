<template>
    <BContainer>
        <div class="toast-container position-fixed p-3" />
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
                <NoteRow
                    v-for="note,i in notesList"
                    :key="i"
                    :note="note"
                    @delete="deleteNote(i)"
                />
            </BCol>
        </BRow>
    </BContainer>
</template>

<script>
import axios from "axios";
import NoteRow from "./Report_NotesRow.vue";
import { useToast } from "bootstrap-vue-next";
import { useModal } from "bootstrap-vue-next/composables/useModal";

const token = { xsrfCookieName: "csrftoken", xsrfHeaderName: "X-CSRFToken" };

export default {
    setup: function () {
        const { show } = useToast();
        return { show, createModal: useModal().create };
    },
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
                    this.getNotesList();
                    this.show({
                        body: "Points sauvegardé",
                        variant: "success",
                        noCloseButton: true,
                    });
                },
            ).catch(
                (error) => {
                    console.log(error);
                    this.show({
                        body: "Problème survenue durant la sauvegardes des notes",
                        variant: "danger",
                        noCloseButton: true,
                    });
                },
            );
        },
        deleteNote(index) {
            console.log(this.notesList[index]);
            const studentName = `${this.notesList[index].student_info.student.first_name} ${this.notesList[index].student_info.student.last_name}`;
            this.msgInfo = `${studentName} `;
            this.createModal({
                body: "L'élève sera exclus de la cotation",
                title: "Êtes-vous sûre ?",
                okTitle: "Oui",
                okVariant: "danger",
                cancelTitle: "Non",
                centered: true,
            }).show().then((resp) => {
                if (resp.ok) {
                    return axios.delete(`/report/api/note/${this.notesList[index].id}/`, token)
                        .then((response) => {
                            console.log(response);
                            delete this.notesList[index].id;
                            this.notesList[index].note = null;
                            this.notesList[index].comment = null;
                            this.msgInfo = `${this.notesList[index].student_info}`;
                            this.show({
                                body: "Note supprimée",
                                variant: "success",
                                noCloseButton: true,
                            });
                        }).catch((err) => {
                            this.show({
                                title: "Une erreur s'est produite à la suppréssion",
                                body: err,
                                variant: "danger",
                                noCloseButton: true,
                            });
                        });
                }
            });
        },
    },
    mounted: function () {
        this.getNotesList();
    },
};

</script>
