Constructing the translations model manually
============================================

It's also possible to create the translated fields model manually:

.. code-block:: python

    from django.db import models
    from parler.models import TranslatableModel, TranslatedFieldsModel
    from parler.fields import TranslatedField


    class MyModel(TranslatableModel):
        title = TranslatedField()  # Optional, explicitly mention the field

        class Meta:
            verbose_name = _("MyModel")

        def __unicode__(self):
            return self.title


    class MyModelTranslation(TranslatedFieldsModel):
        master = models.ForeignKey(MyModel, related_name='translations', null=True)
        title = models.CharField(_("Title"), max_length=200)

        class Meta:
            unique_together = ('language_code', 'master')
            verbose_name = _("MyModel translation")

This has the same effect, but also allows to to override
the :func:`~django.db.models.Model.save` method, or add new methods yourself.


Sharing translated fields between abstract models
-------------------------------------------------

For fields shared by several translation models, declare the database fields
on an abstract subclass of ``TranslatedFieldsModel``. Pair each concrete
``TranslatableModel`` with a concrete translation model. Only the concrete
translation model declares the ``master`` relation, so each pair has its own
translation table.

.. code-block:: python

    from django.db import models
    from parler.fields import TranslatedField
    from parler.models import TranslatableModel, TranslatedFieldsModel


    class AbstractPage(TranslatableModel):
        title = TranslatedField()

        class Meta:
            abstract = True


    class AbstractPageTranslation(TranslatedFieldsModel):
        title = models.CharField(max_length=140)

        class Meta:
            abstract = True


    class ArticlePage(AbstractPage):
        pass


    class ArticlePageTranslation(AbstractPageTranslation):
        master = models.ForeignKey(
            ArticlePage, related_name='translations', on_delete=models.CASCADE
        )

        class Meta:
            constraints = [
                models.UniqueConstraint(
                    fields=['language_code', 'master'],
                    name='unique_article_page_translation_language',
                )
            ]

Use the same pattern for another concrete page type, with its own
``master`` relation and constraint name. The ``TranslatedFields`` shortcut
needs a concrete model because it creates the translation model immediately.
